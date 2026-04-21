_You said that operations add complexity to POs in VDM operations. Can you explain more about that?_

**Okay, so if you think about a VDM explicit function to start with, that is a simple expression and there is always a single path through that expression to get to some sub-expression, yes?**

_Yes, that makes sense._

**So if that sub-expression has something that we have to verify, like an arithmetic division which cannot have a zero denominator, we have an unambiguous path from the start of the function to that point. So that path appears in the obligation. We call it the "context" leading up to the "base" obligation at the end, like `x <> 0`.**

_And you're saying that's not as simple with operations?_

**Operations are more complicated, yes. Remember that an explicit operation is a sequence of statements, not an expression. Each of these statements may have branches, like an if/then/else, and there are multiple paths that could be taken through the sequence to reach a point with an obligation.**

_Okay. So the path context in the POs must be quite complicated too._

**Well, yes and no. In principle, yes each PO context would have to consider all possible paths to get to the base obligation. But in practice that's too complicated for all but the simplest operations.**

_So what happens instead?_

**We generate multiple POs.**

_One for each... what?_

**For each path to the base obligation. So we reduce the hideous complexity of the operation context to a set of much simpler cases that look more like function POs with a simpler context.**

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

_But... how?_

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

**We have a [separate conversation](Loop-Invariant-Annotations) about it, because it will take a while! :-)**

_Okay, but before we dive into that, what happens when an operation calls another operation?_

**Okay, that's an important piece of the picture with operations too. This is also more complicated than with functions, since operation calls can update state and throw exceptions, as well as returning values.**

_Though they don't complicate the path. I mean, they're lot loopy or branching._

**That's right, unless they throw exceptions. But that's still something we can't deal with in the operation POG. The branching is too difficult to deal with naively.**

_Okay, so we'll keep it simple. So what happens?_

**Let's change our example and find out:**

```
state Sigma of
	sv : nat
	xv : nat
end

operations
	op: nat ==> nat
	op(a) ==
	(
		sv := a + 1;

		if a > 10
		then op2(a + 1)
		else sv := sv * 2;

		return 1/sv   -- proof obligation here!
	);

	op2: nat ==> ()
	op2(a) ==
		xv := sv + a;
```

**Notice that I've added a new state variable, and an `op2` operation that updates it, which is called when `a > 10` in the original operation.**

_So what do the POs look like?_

**Here you go:**

```
> pog
Generated 4 proof obligations:

Proof Obligation 1: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 16:17
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    ((a > 10) =>
      (forall xv:nat & -- Call to op2
        sv <> 0))))

Proof Obligation 2: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 16:17
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    (not (a > 10) =>
      (let sv : nat = (sv * 2) in
        sv <> 0))))

Proof Obligation 3: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 16:17
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    ((a > 10) =>
      (forall xv:nat & -- Call to op2
        is_nat((1 / sv))))))

Proof Obligation 4: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 16:17
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    (not (a > 10) =>
      (let sv : nat = (sv * 2) in
        is_nat((1 / sv))))))

> 
```

**Okay, let's take them one at a time. Notice that all the POs are on line 16, for a start. That's the location of the `return 1/sv`.**

_Strange. I was expecting something on the operation call?_

**No. The `op2` call has no obligation placed on it -- no precondition or argument type requirements, say. So the call influences the context, but does not cause obligations itself in this case. Similarly, `op2` has nothing controversial within it. So everything happens at that return statement in `op`.**

_Okay. So for POs #1 and #3, it just says the `xv` variable could change?_

**Right. That's because `op2` clearly changes `xv`, even though there is no `post` or `ext` clause or `pure` qualifier to tell us what the operation does.**

_And we know it only updates `xv`?_

**By analysing the body, yes. In more complex cases, we can look at any operation calls that `op2` makes, and considers their updates and so on transitively across the specification. An `ext` clause really ought to specify that, but we calculate it anyway.**

_But we don't know much about how `xv` changes?_

**That's true. Since there is no postcondition, all we know is that `xv` can change, which may mean that obligations following the call are harder to discharge.**

_Okay. So what should we do to fix that?_

**We can add a `post` clause to `op2` to make it more explicit.**

```
	op2: nat ==> ()
	op2(a) ==
		xv := sv + a
	post sv = sv~ and xv >= sv~;
```

**So now we're explicitly saying that `sv` isn't changed, but `xv` may be increased. That is similar to adding `ext wr xv`. Let's try the POG again, just looking at PO #1:**

```
Proof Obligation 1: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 16:17
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    ((a > 10) =>
      (let $oldState = mk_Sigma(sv, xv) in
        (forall xv:nat & post_op2((a + 1), $oldState, mk_Sigma(sv, xv)) => -- Call to op2
          sv <> 0)))))
```

**So the PO doesn't know what the `post_op2` does, but we know that sv is not changed, and we have saved the "old" state, before the call, to pass to the `post_op2`, along with whatever new state the update to `xv` produces.**

_And what does `qc` make of that?_

**It says:**

```
> qc 1
PO #1, MAYBE in 0.039s
> 
```

_Well, at least it didn't find any problems._

**Exactly. We have improved the postcondition of `op2`, which has given the obligation more to work with by calling `post_op2`, but it still looks as though the specification may be okay.**

_And the PO context doesn't say exactly what the operation does?_

**It considers all of the possibilities (the `forall`), qualified by the postcondition (the call of `post_op2`). If the postcondition was very explicit, there might only be one value that `xv` could have -- `sv + a`. In fact it would be simpler in a way to declare `op2` as an implicit operation defined only by its postcondition, at least while we are designing the model. The postcondition is still useful, and entirely defines what the operation does. This is the design approach in the original VDM method, in fact. All operations start as implicit definitions, only becoming concrete as the modelling progresses.**

```
	op2(a : nat)
	ext wr xv rd sv     -- xv is updated; sv is only read
	post xv = sv + a;
```

**The obligation you get is exactly the same, because it is being accessed via `post_op2`. And `qc` can still analyse the obligation, because although `op2` is implicit, it is not being explicitly called from the PO.**

_Ah! I see! I always wondered why implicit operations existed. So really, we're saying that the `post` clause of the operation is enough to satisfy the obligations, even though the explicit body of `op2` isn't defined yet?_

**Yes, you could look at it that way. In fact there is a `pogdep` command that will tell you which POs depend on any particular constraint function, like `post_op2` in this case:**

```
> pogdep post_op2
Obligations dependent on post_op2:

Proof Obligation 1: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 16:17
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    ((a > 10) =>
      (let $oldState = mk_Sigma(sv, xv) in
        (forall xv:nat & post_op2((a + 1), $oldState, mk_Sigma(sv, xv)) => -- Call to op2
          sv <> 0)))))

Proof Obligation 3: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 16:17
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    ((a > 10) =>
      (let $oldState = mk_Sigma(sv, xv) in
        (forall xv:nat & post_op2((a + 1), $oldState, mk_Sigma(sv, xv)) => -- Call to op2
          is_nat((1 / sv)))))))

Proof Obligation 5: (Unproved)
op2; post_op2: total function obligation in 'DEFAULT' (test.vdm) at line 21:13
(forall a:nat, oldSigma:Sigma, Sigma:Sigma &
  is_(post_op2(a, oldSigma, Sigma), bool))

Proof Obligation 6: (Unproved)
op2: operation satisfiability obligation in 'DEFAULT' (test.vdm) at line 19:5
(forall a:nat, oldstate:Sigma &
  exists newstate:Sigma & post_op2(a, oldstate, newstate))

> 
```

**You see that all of the selected POs include a dependency on `post_op2`? So this particular postcondition has to be able to satisfy these POs.**

_What would happen if there was a precondition?_

**Two things change. You get a separate PO to say that the precondition will always be met at the point of the call. But the call obligation itself also uses `pre_op` to further qualify the states, along with the `post_op`, like this:**

```
    ...
	forall xv:nat &
	    pre_op2((a + 1), $oldState) and
		post_op2((a + 1), $oldState, mk_Sigma(sv, xv)) => -- Call to op2
	...
```

_You mean we know the precondition holds at this point, so we can include it in the mix to help to clarify what state we're in?_

**Exactly. The separate PO tells us that the precondition is always met, as an _obligation_. But the operation call can then use that fact in the context for the call itself. It may eliminate some `xv` values, for example.**

_Okay, that makes sense. One more thing...?_

**Go on.**

_What happens if operations return values, as well as updating state?_

**Ah yes, thanks for the reminder. Okay, so let's tweak our example lightly and update a state variable via an operation call that returns a value, rather than the operation updating it:**

```
state Sigma of
	sv : nat
end

operations
	op: nat ==> nat
	op(a) ==
	(
		sv := op2(a + 1);
		return 1/sv   -- proof obligation here!
	);

	op2(a : nat) r : nat
	post r > a;
```

**So we update `sv` with the return value of `op2`. As defined, `op2` could also change the state because it is implicit and has no `ext` clause, but we set `sv` to the return value after the call anyway. The important PO looks like this:**

```
Proof Obligation 1: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 10:17
(forall a:nat, mk_Sigma(sv):Sigma &
  (let $oldState = mk_Sigma(sv) in
    (forall sv:nat, $op2:nat & post_op2((a + 1), $op2, $oldState, mk_Sigma(sv)) => -- Call to op2
      (let sv : nat = $op2 in
        sv <> 0))))
```

_So... what's that `$op2`?_

**That's the return value from `op2`. So that is now included in the "possible changes" as a result of calling `op2`, and we know that it must be a `nat` value. But you see that it is immediately used to update `sv` before the final test of `sv`.**

_Ah yes, so that "dollar value" is a temporary copy of the result, before it is used to update `sv`. And presumably, since the postcondition says that it must be greater than the `a` value passed in, the `post_op2` call will enforce that?_

**Yes! So `sv` will be greater than `a + 1`, and since `a` is a `nat`, that must not be zero. So `qc` can't break it:**

```
> qc 1
PO #1, MAYBE in 0.589s
> 
```

_Good! And I suppose this extends to other cases?_

**Yes, you can call multiple operations in an expression, or pass operation values to other operations and so on. The POs get a little more complicated, but you can try them for yourself. The important thing is the principle: the PO quantifies over the "ambiguity" and then qualifies the possibilities with some sort of constraint. That's an important idea and we'll come across the same thing when we look at loop obligations.**

_Okay, but one last thing before we do that...?_

**What's that?**

_What happens when operations recurse? I mean, when functions recurse, we can add measures and that produces POs. So is it the same for recursive operations?_

**Almost yes, but it's slightly different. One big difference with operations is that they don't necessarily have to terminate, whereas functions do. So you can optionally add something to verify that a recursive operation does stop recursing, but it does not prove general termination of operations.**

_Okay. So do you add a "measure" clause, like functions?_

**No, you use a different annotation, `@OperationMeasure`, applied to the operation definition, like this:**

```
	-- @OperationMeasure(a)
	fac: nat ==> nat
	fac(a) ==
		if a = 1
		then return 1
		else return a * fac(a-1);
```

**The expression in brackets after the annotation is like the expression after a `measure` clause -- that is, the value of the expression must decrease for every recursive call. You can reason about parameters to the operation, and state data.**

_Why not just have a `measure` clause on operations as well as functions?_

**We thought about it. It would be possible, though it's a more invasive (grammar) change than an annotation. Plus operation measures aren't quite the same as function measures, since operations are allowed to loop infinitely. So measures for operations are doing something subtly different, possibly testing system state, for example.**

_So what do the POs look like?_

**You get one PO for every recursive path through the operation body. In this case there is only one:**

```
Proof Obligation 1: (Unproved)
fac: recursive operation obligation in 'DEFAULT' (test.vdm) at line 7:25
(forall a:nat &
  (let MEASURE_3$ : nat = a in             -- Calculate the current measure at the start
    (not (a = 1) =>
      MEASURE_3$ > measure_fac(a - 1))))   -- At the recusive call, the new measure should be less
```

**So hopefully you can see this calculates the measure expression at the start and saves the value in a ghost variable called "MEASURE_3$" (the _3 is the line number of the definition). Then the path through the operation calculates the measure with `a - 1` as it would be passed down to the next recursive level. And finally, the value of the new measure expression should be less than that at the start.**

_And you would get an obligation for each path through the operation?_

**For each path that leads to a recursive call, yes. This example only has one recursive point though. In general, as with functions, recursion in operations can be more complex, involving mutual recursion or recursive cycles. For example, if the `fac` example mutally calls a similar operation in another module, which just calls back to the first one, the POs could look like this:**

```
module A
...
	state Sigma of
...
	-- @OperationMeasure(a)
	fac(a) ==
		if a = 1
		then return 1
		else return a * B`fac(a-1)  -- Call the fac in module B
	pre a > 0;

module B
...
	state Gamma of
...
	-- @OperationMeasure(b)
	fac(b) ==
		if b = 1
		then return 1
		else return b * A`fac(b-1)  -- Call the fac in module A
	pre b > 0;

Proof Obligation 2: (Unproved)
fac: recursive operation obligation in 'A' (test.vdm) at line 16:21
(forall a:nat, mk_Sigma(sv):Sigma & pre_fac(a, mk_Sigma(sv)) =>
  (let MEASURE_12$ : nat = a in
    (not (a = 1) =>
      (forall $oldState:B`Gamma &             -- Quantify
        (B`pre_fac((a - 1), $oldState) =>     -- Qualify
          MEASURE_12$ > B`measure_fac(a - 1, $oldState))))))

Proof Obligation 6: (Unproved)
fac: recursive operation obligation in 'B' (test.vdm) at line 36:25
(forall b:nat, mk_Gamma(xv):Gamma & pre_fac(b, mk_Gamma(xv)) =>
  (let MEASURE_32$ : nat = b in
    (not (b = 1) =>
      (forall $oldState3:A`Sigma &            -- Quantify
        (A`pre_fac((b - 1), $oldState3) =>    -- Qualify
          MEASURE_32$ > A`measure_fac(b - 1, $oldState3))))))
```

**So notice that I've split the operation between two modules, `A` and `B`, and added `Sigma` and `Gamma` states in those two modules. I've also added preconditions on both `fac` operations. So now, instead of just calling `measure_fac(a-1)`, the call is prefixed by `forall` and `pre_fac` checks, and passes a state vector, a bit like the precondition call, since the measure can reason about state variables.**

_That looks a bit like the `forall` and postcondition checks that we had before, with operation calls?_

**Yes, exactly. It's the same "quantify-qualify" pattern that we've used before. We don't know the state of the remote module, so we quantify over all possibilities, qualifed by the precondition that must be met to allow the call to be made. The precondition itself is checked by a separate PO, so we know that it will always be true at this point. So we are using it to qualify the possible states that the module can be in.**

_So what do measures do in mutual recursion cases like this?_

**It's the same as with functions. If the call sequence is A, B, A, B etc, then the measure between every A-B call and every B-A call must be decreasing. Think of it as a cycle of calls, where each step has a decreasing measure. Direct recursion is then just a special case of a function or operation calling itself as a decreasing cycle of one. So in our simple case above, the argument passed to each operation is a valid measure, because it always decreases.**

_And if I didn't add these measures?_

**You would get warnings that describe the cycles detected. For our example:**

```
Warning 5013: Mutually recursive cycle has no measure in 'A' (test.vdm) at line 12:5
Cycle: [A`fac, B`fac, A`fac]
Warning 5013: Mutually recursive cycle has no measure in 'B' (test.vdm) at line 32:5
Cycle: [B`fac, A`fac, B`fac]
```

**Notice that the same cycle is reported from the two "ends" -- in general, you would have a warning for each call step on the cycle without a measure, referring to the other steps.**

_Phew! So is that everything for operations?_

**For now, yes. Do you want to look at loops next?**

_Okay, let's go [there next](Loop-Invariant-Annotations)._