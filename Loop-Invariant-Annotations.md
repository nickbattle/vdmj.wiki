_You said that loops add complexity to POs in VDM operations. Can you explain more about that?_

**Okay, so if you think about a VDM explicit function to start with, that is a simple expression and there is always a single path through that expression to get to some sub-expression, yes?**

_Yes, that makes sense._

**So if that sub-expression has something that we have to verify, like an arithmetic division which cannot have a zero denominator, we have an unambiguous path from the start of the function to that point. So that path appears in the obligation. We call it the "context" leading up to the "base" obligation at the end, like `x <> 0`.**

_And you're saying that's not as simple with operations with loops?_

**Operations are complicated even without loops!**

**Remember that an explicit operation is a sequence of statements, not an expression. Each of these statements may have branches, like an if/then/else, and there are multiple paths that could be taken through the sequence to reach a point with an obligation.**

_Okay. So the path context in the POs must be quite complicated too._

**Well, yes and no. In principle, yes each PO context would have to consider all possible paths to get to the base obligation. But in practice that's too complicated for all but the simplest operations.**

_So what happens instead?_

**We generate multiple POs.**

_One for each...?_

**For each path to the base obligation. So we reduce the hideous complexity of the operation context to a set of much simpler cases that look more like function POs with a simple context.**

_I think that makes sense, but can you show me an example?_

**Sure. Look at this simple operation:**

```
state Sigma of
	sv : nat
end

operations
	op: nat ==> nat
	op(a) ==
	(
		if a > 10
		then sv := sv + 1
		else sv := sv * 2;

		return 1/sv   -- proof obligation here!
	);
```

**So you can see that there is an if/then/else branch that either increments or doubles a state variable, and then returns its reciprocal. This is obviously nonsense, but it just helps us to understand what happens. So how many POs will the final return statement division produce?**

_I think there should be two, one for each path to the base, for the then and else paths respectively._

**Nope. There are four.**

_But...?_

**Well, you probably missed it, but the return type of the operation is a `nat`, but the reciprocal is a `real`. So actually there are two base obligations on the return, one that `sv <> 0` and one that `is_nat(1/sv)`. Then there are two paths to get to each, as you say. Here's the full PO list:**

```
> pog
Generated 4 proof obligations:

Proof Obligation 1: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 13:17
(forall a:nat, mk_Sigma(sv):Sigma &
  ((a > 10) =>
    (let sv : nat = (sv + 1) in
      sv <> 0)))

Proof Obligation 2: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 13:17
(forall a:nat, mk_Sigma(sv):Sigma &
  (not (a > 10) =>
    (let sv : nat = (sv * 2) in
      sv <> 0)))

Proof Obligation 3: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 13:17
(forall a:nat, mk_Sigma(sv):Sigma &
  ((a > 10) =>
    (let sv : nat = (sv + 1) in
      is_nat((1 / sv)))))

Proof Obligation 4: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 13:17
(forall a:nat, mk_Sigma(sv):Sigma &
  (not (a > 10) =>
    (let sv : nat = (sv * 2) in
      is_nat((1 / sv)))))

```

**So you can see the `a > 10` cases and the `not (a > 10)` cases, for each base obligation.**

_Ah okay. Yes, I see what that's doing. I also notice the `mk_Sigma` forall parameter for the state?_

**Yes, that's another difference from functions. With operation POs, we have to allow for all possible system states. So there is a `mk_Sigma` pattern that gives bindings for each state variable -- here just `sv`, but of course you can have more state fields.**

_And it looks like state is updated by redefining a variable in scope? Like the `let sv : nat = sv + 1` case?_

**Right. That's another difference. Operations can update state values, but a PO is just an expression, so it can't naively update a variable. But it has to know that an update has happened on a path, so we do that by replacing the variable with another value, with a more local scope -- after that `let` the `sv` has a different value. Normally the typechecker would give you warnings about variable hiding if you did this in your own specification, but it's useful in POs.**

_Couldn't you do it by creating new names, like `sv$2` or something?_

**Yes, that's another approach. But then you have to do a lot of variable substitution to make sure you're using the right variables in each context step. By overridding the value, we can keep it simpler, at the risk of a little confusion.**

_Okay. So what about loops? They have multiple paths, but... you don't know how many?_

**Right! That's the big difference with loops. We can't predict ahead of time how many loops there will be, except in simple cases. You could "unwind" simple loops into sequential statements and then calculate the paths as above, but that gets difficult with more complex cases, especially with nested loops.**

_So what do we do?_

**We make it the user's problem! :-)**

_You're kidding._

**Well, a little yes, but basically we need more information from the user to be able to generate useful obligations. Have you come across the idea of _loop invariants_ before?**

_Yeah... remind me?_

**A loop invariant is a bool predicate that is true before the loop, and at the start of each loop iteration, and at the end of each loop iteration, and after the loop completes.**

_But presumably it checks something useful?_

**Right. You could just say `1+1=2` or `true`, but that wouldn't be useful. In general, we need to reason about the variables that the loop is modifying, to show how they relate to each other.**

_Hmmm... that sounds tricky. I mean, simple cases are easy but, in general, that's hard?_

**Yes, that's what I mean by us making it the user's problem, though it may be possible to automatically find loop invariants in future. For now though, you have to annotate your own loops.**

_Annotate?_

**An annotation is just a comment that you add to the specification before the loop, with a special syntax. In this case it's something like `-- @LoopInvariant(a + b = c)`. The annotation has to be at the start of the comment like this.**

_You'd better show me again, sorry..._

**No problem. Let's tweak our example to create a loop:**

```
	op: nat ==> ()
	op(a) ==
	(
		dcl local : nat := 0;
		sv := a;

		while (sv > 0) do
		(
			sv := sv - 1;
			local := local + 1
		)
	);
```
**That's a simple loop that counts down the `sv` variable from `a`, while incrementing the `local` variable. At the end, `sv` will be zero and `local` will be `a`.**

_Okay, that's simple. But where is the invariant?_

**So firstly, I want to show what happens without the invariant. If we try to generate POs, it will generate loop obligations but tell us that the invariant is missing. Here's the first PO:**
```
Proof Obligation 1: (Unproved)
check invariant before while condition
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 12:9
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (-- Missing @LoopInvariant, assuming true at 12:9
        (let $LoopInvariant : bool = true in
          $LoopInvariant)))))
```
**Notice that the comment says, "check invariant before while condition"? So this is saying that there ought to be a loop invariant and we need to check it is true before the loop. The context shows the creation of `local` and the setting of `sv` before the loop, but then it says, `-- Missing @LoopInvariant, assuming true` and it creates a `$LoopInvariant` placeholder, which is true.**

_Hmm... so as it stands, that PO is trivially true?_

**Right. It's just there to encourage you to create a sensible invariant. It doesn't actually constraint the specification. If we give it to QuickCheck, it says:**

```
> qc 1
PO #1, PROVABLE by trivial $LoopInvariant in 0.005s
> 
```

_So a real loop invariant would have to say that the two variables are going up and down in a predictable, related way?_

**Yes. In fact if we add the `local` and `sv` variables together, the result is always the starting value, `a`. This is a common pattern in loop invariants that process one variable "into" another in some way. So let's add that as an annotation and see how the obligation changes:**

```
	-- @LoopInvariant(sv + local = a)
	while (sv > 0) do
	(
	...

Proof Obligation 1: (Unproved)
check invariant before while condition
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 12:38
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      ((sv + local) = a))))
```
**So notice now that the warning comment has gone, and the obligation checks that `sv + local = a` before the loop.**

_Okay, and that seems pretty easily provable?_

**Agreed, though QuickCheck finds it difficult to _disprove_ because it doesn't work symbolically and there are an infinite number of natural numbers for it to consider. So it gives a `MAYBE` result.**

_Unfortunate. But I guess this obligation looks provable anyway. Presumably there are other POs for other points in the loop, in this case?_

**Very good! Yes, let's look at them all:**

```
> pog
Generated 4 proof obligations:

Proof Obligation 1: (Maybe)
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 12:38
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      ((sv + local) = a))))

Proof Obligation 2: (Unproved)
check invariant before each while body
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 14:9
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      ((sv > 0) =>
        ((sv + local) = a)))))

Proof Obligation 3: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 15:22
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall local:nat, sv:nat &
        (((sv + local) = a) and (sv > 0) =>
          (sv - 1) >= 0)))))

Proof Obligation 4: (Unproved)
check invariant after each while body
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 14:9
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall local:nat, sv:nat &
        (((sv + local) = a) and (sv > 0) =>
          (let sv : nat = (sv - 1) in
            (let local : nat = (local + 1) in
              ((sv + local) = a))))))))

```
**So you'll notice these are similar to each other. We've looked at PO #1. But PO #2 is for the start of the first while loop iteration. Notice that it includes a `sv > 0` context, because that's the while-loop condition that must be true if the loop happens at all.**

_Got it. And PO#3 is a subtype obligation to make sure the decrement of the `sv` value is a `nat`. But that includes context that says `forall local:nat, sv:nat & ((sv + local) = a) and (sv > 0) =>`. What's that about?_

**Well spotted! So that's saying that in an arbitrary loop iteration, all we know is that for the possible settings for `local` and `sv`, the loop invariant must hold and the while condition must have passed too. So that's the basis that we have for trying to show that the `sv` decrement is legal.**

_This is strange. You mean we don't know the exact values of the loop modified variables?_

**That's right. We know the general case, as given to us by the invariant. But we don't know precisely what the state is for any given loop iteration. There is some ambiguity here, but the `forall` and invariant mean that we are covering all cases.**

_Hmm, okay. So then PO#4 says it's a check after the loop body. So that takes the situation at the start, modifies it according to the body, and then asserts that the invariant must still hold?_

**Exactly. So you can see this feels like an inductive proof pattern? We create a PO for the initial loop entry, then show that if the invariant holds at the start, then it holds at the end. That means it holds for the start of the next loop, and so on for any number of loops.**

_Ah! Yes, I thought that pattern was familiar. Why isn't there an obligation for the point after the loop?_

**The problem is that the context for that obligation would have to use the invariant to constrain the possible values after the loop, along with the fact that the while-condition is false. Then, the base obligation verifies that the invariant is met. Well of course it is, because that's the context for this position in the specification! So actually, there is no point in producing this obligation, as it is trivially true. Like this:**

```
     ...
      (forall local:nat, sv:nat &
        (((sv + local) = a) and (not (sv > 0)) =>
		  (sv + local) = a)))))
```

**If we cause another obligation after the loop, you would see the context above. So the check after the loop is implicit in what follows it.**

_Okay, so what does QuickCheck make of these POs?_

**Let's try:**
```
> qc
PO #1, MAYBE in 0.002s
PO #2, MAYBE in 0.003s
PO #3, MAYBE in 0.284s
PO #4, MAYBE in 0.238s
> 
```
**That may be a bit disappointing. But remember, this invariant is correct (I assert, without proof!), so QuickCheck won't find any counterexamples. It says `MAYBE` because it hasn't tried all possible natural numbers -- it can't.**

_Could we try deliberate breaking the invariant?_

**LOL, of course, let's try:**
```
	-- @LoopInvariant(sv * local = a)  -- NOTE! CHANGED "+" to "*" !!

> qc
PO #1, FAILED in 0.001s
Counterexample: sv = 0, a = 1
...
PO #2, FAILED in 0.001s
Counterexample: sv = 0, a = 1
...
PO #3, MAYBE in 0.247s
PO #4, FAILED in 0.001s
Counterexample: local = 0, sv = 2, a = 0 @PO line #4
----
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall local:nat, sv:nat &
        (((sv * local) = a) and (sv > 0) =>
          (let sv : nat = (sv - 1) in
            (let local : nat = (local + 1) in
              ((sv * local) = a))))))))
>
```
**So now they have counterexamples, except the subtype one, which may still be correct (it has nothing to do with the invariant as such). Notice also that the PO#4 reports a counterexample "@PO line #4"?**

_Which means...?_

**Line #4 in the PO is the `forall local:nat, sv:nat &` quantifier. It's saying that this is the forall that failed because of the variables in the counterexample, to try to help you understand what's wrong. One problem with operation POs is that you get these multi-layer foralls, and often counterexamples are found deep inside the PO, even though the same variables are also bound in outer levels.**

_So this is saying that the counterexample was bound at line #4, and those values pass the invariant check and the `sv > 0` check, and can be modified by the body, but then at the end they don't satisfy the invariant._

**Precisely. And no wonder, that invariant is nonsense! But hopefully you can see that an obligation like this might catch a subtle error in the loop invariant.**

_Right, I get the idea. So that's how we handle while-loops. Are the various for-loops the same?_

**Roughly, yes, but there are some differences. Let's tweak our example to be a for-loop and see what happens:**

```
		-- @LoopInvariant(sv + local = a)
		for x = 1 to a do
		(
			sv := sv - 1;
			local := local + 1
		)
...

> pog
Generated 3 proof obligations:

Proof Obligation 1: (Unproved)
check invariant at first for-loop
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 12:38
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (let x : nat1 = 1 in
        ((sv + local) = a)))))

Proof Obligation 2: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 15:22
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall x:nat1, local:nat, sv:nat &
        (((x >= 1) and (x <= a)) and ((sv + local) = a) =>
          (sv - 1) >= 0)))))

Proof Obligation 3: (Unproved)
invariant preservation for next for-loop
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 14:9
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall x:nat1, local:nat, sv:nat &
        (((x >= 1) and (x <= a)) and ((sv + local) = a) =>
          (let sv : nat = (sv - 1) in
            (let local : nat = (local + 1) in
              (let x : nat1 = (x + 1) in
                ((sv + local) = a)))))))))

```
**So you'll notice that this generates fewer obligations, and only two really matter for the loop. PO#1 tests the first loop iteration, when `x = 1` and PO#3 checks that if the loop index is in scope and the invariant passes at the start of a loop, then the invariant is true for the next `x` value at the end of the loop.**

_Why no before and after POs this time?_

**With for-loops, there is a variable (here, `x`) bound by the loop, and this can be included in the loop invariant. But obviously that variable is not in scope outside the loop, so we can't make a naive invariant check there.**

_Ah yes, of course. But if there were obligations after the loop, those would see the effect of the loop in their context, presumably?_

**That's right. Let's try adding `let z = 1/sv in skip` after the loop. That does nothing, but lets us see what is in the context at that point:**

```
...
Proof Obligation 4: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 19:18
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall local:nat, sv:nat &
        (((sv + local) = a) =>
          sv <> 0)))))
```
**So you can see that this extra PO includes the invariant, because it doesn't reason about the loop variable (which is out of scope now). If the invariant had used `x`, then you would get an error message, saying:**
```
Error 6007: At least one @LoopInvariant must be independent of x in 'DEFAULT' (test.vdm) at line 13:9
```
**You are allowed to define multiple `@LoopInvariant` clauses for a loop, but with for-loops at least one of them must be independent of the loop variable. Invariants are "anded" together if you declare several like this.**

_Ah, I see, so the ones with loop variables are used inside the loop, and those without are used outside?_

**Almost. Everything is used inside, and those without `x` are used outside.**

_Got it. So does that cover for-loops?_

**Just one more thing. With for-set and for-seq loops, you can include a "ghost variable" in the invariant.**

_Sounds spooky!_

**Ha! The point is, if you say, `for all x in set {1,2,3} do...`, what order will the loop execute in?**

_Oh. I've never thought about that. Sets don't have a defined order, so I'm not sure._

**Right. So for-set loops have to be slightly different. Let's tweak the example yet again:**

```
	-- @LoopInvariant(sv + local = a)
	for all x in set {1, ..., a} do
	...

> pog
Generated 4 proof obligations:

Proof Obligation 1: (Unproved)
check invariant before for-loop
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 12:38
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (let GHOST$ : set of nat1 = {} in
        ((sv + local) = a)))))

Proof Obligation 2: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 15:22
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall GHOST$:set of nat1, x:nat1, local:nat, sv:nat &
        ((x in set ({1, ..., a} \ GHOST$)) and ((sv + local) = a) =>
          (let GHOST$ : set of nat1 = (GHOST$ union {x}) in
            (sv - 1) >= 0))))))

Proof Obligation 3: (Unproved)
invariant preservation for next for-loop
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 14:9
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall GHOST$:set of nat1, x:nat1, local:nat, sv:nat &
        ((x in set ({1, ..., a} \ GHOST$)) and ((sv + local) = a) =>
          (let GHOST$ : set of nat1 = (GHOST$ union {x}) in
            (let sv : nat = (sv - 1) in
              (let local : nat = (local + 1) in
                ((sv + local) = a)))))))))

Proof Obligation 4: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 19:18
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (let GHOST$ : set of nat1 = {1, ..., a} in
        (forall local:nat, sv:nat &
          (((sv + local) = a) =>
            sv <> 0))))))

```
**So you'll see there is a variable called `GHOST$` being used? It starts as the empty set, and then accumulates values as each member of the loop set is chosen. That variable is in scope for the invariant, so it can reason about "what has been done so far". And finally, of course, after the loop the `GHOST$` value is the complete set, here `{1, ..., a}`.**

_So... is that variable real? I mean, is it something that actually occurs during a simulation?_

**Yes and no. It's a ghost, which means it only exists for internal purposes. But the interpreter does add the variable to the runtime environment when it is evaluating loops with invariants, so when you step through, perhaps trying to debug your invariant, you can see the `GHOST$` value. But you can't just use it in your spec, like any other variable. You can use it in the invariant though, meaning "the cases done so far". So you might see something like `-- @LoopInvariant(total = sum(GHOST$))`, assuming `total` should always be the sum of the cases so far.**

_But what about if I had nested for-set loop? Wouldn't the ghosts get confused?_

**Yes, there is a danger -- it _should_ work, but it's a lot less confusing if the loops have different ghost names. So you can use `@LoopGhost(inner_ghost)` or something to give a loop an explicit ghost variable name.**

_You mentioned the runtime environment. Does that mean loop invariants are checked at runtime?_

**Yes. In fact if you single-step a loop execution, you will occasionally see control flick up to the @LoopInvariant comment when the value is being checked. Now that you know how these work though, you should understand what's happening. You can even put a breakpoint on the invariant annotation itself, if that helps, but remember it's not a function call, so control jumps to the invariant annotation as you step through the loop. Here's a screenshot of a loop invariant failure in VSCode:**

![LoopInvariantFail](images/LoopInvariantFail.png)

_Maybe all this has driven me loopy!_

**That would be understandable. It's quite a bit more complicated than the obligation work we've done with functions. But it is rational, and it does allow us to find problems with many more specifications than before this was added.**

_Okay. Dare I ask if there is more to know?_

**Well, just to say that for-seq loops are basically the same idea as for-set loops, but with ghost sequences. Try it for yourself sometime.**

_I will. Anything else?_

**One last annotation to mention... `@LoopMeasure`**

_Does this have anything to do with recursive measures, as with functions?_

**It's related, but this isn't about recursion. It's about loop termination, specifically while-loop termination.**

_You don't bother with for-loops?_

**Their termination is guaranteed, because they work out their loop parameters once at the start, and iterate over a fixed range.**

_Ah yes, of course. But while-loops are different?_

**They can loop forever in principle. So if you _don't want that to happen_, you can define a `@LoopMeasure` which is an expression whose value should be a natural number that decreases towards zero.**

_Just like function measures._

**Yes, it's the same idea, but here used to prove termination of a loop rather than termination of a recursive function invocation. So in our original while-loop example, the variable `sv` would be a valid measure of the loop, because it decreases with each loop iteration, stopping at zero.**

_So what happens if we add that @LoopMeasure annotation?_

**You get a new proof obligation of course! Let's try:**

```
		-- @LoopInvariant(sv + local = a)
		-- @LoopMeasure(sv)
		while sv > 0 do
		(
		...

Proof Obligation 1: (Unproved)
check measure after each while body
op: loop invariant obligation in 'DEFAULT' (test.vdm) at line 15:9
(forall a:nat, mk_Sigma(sv):Sigma &
  (let local : nat = 0 in
    (let sv : nat = a in
      (forall local:nat, sv:nat &
        (((sv + local) = a) and (sv > 0) =>
          (let loop_measure_13 : nat = sv in
            (let sv : nat = (sv - 1) in
              (let local : nat = (local + 1) in
                sv < loop_measure_13))))))))
```

**So note that this is saying that for every loop iteration, if we pick up `sv` and call it `loop_measure_13` at the start, we can check `sv` again at the end and it will be less than the saved value.**

_Why 13?_

**It's because the loop annotation is on line 13, otherwise we would need some way to invent a unique name that doesn't clash with those already declared.**

_Okay. And is this checked by the runtime as well? I mean, that `loop_measure_13` is another ghost, isn't it?_

**Yes, it's ghostly, so you can't refer to that variable directly. But you can see the value in the runtime environment as you step through and the decrease is checked at runtime. If we add a breakpoint during a measure, it looks like this in VSCode:**

![LoopMeasureFail](images/LoopMeasureFail.png)

_Cool. Is there more?_

**No, that's everything. Hope that didn't drive you loopy :-)**
