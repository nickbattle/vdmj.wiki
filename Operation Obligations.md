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

**Yes, unless they throw exceptions. But that's still something we can't deal with in the operation POG. The branching is too difficult to deal with naively.**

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
      (let $oldState = mk_Sigma(sv, xv) in
        (forall sv:nat, xv:nat & -- Call to op2, could affect sv, xv
          sv <> 0)))))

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
      (let $oldState = mk_Sigma(sv, xv) in
        (forall sv:nat, xv:nat & -- Call to op2, could affect sv, xv
          is_nat((1 / sv)))))))

Proof Obligation 4: (Unproved)
op: subtype obligation in 'DEFAULT' (test.vdm) at line 16:17
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    (not (a > 10) =>
      (let sv : nat = (sv * 2) in
        is_nat((1 / sv))))))

>  
```

_Ugh... what's that "oldState" there for?_

**Okay, let's take them one at a time. Notice that all the POs are on line 16, for a start. That's the location of the `return 1/sv`.**

_I was expecting something on the operation call?_

**No. The `op2` call has no obligation placed on it -- no precondition or argument type requirements, say. So the call influences the context, but does not cause obligations itself in this case. Similarly, `op2` has nothing controversial within it. So everything happens at that return statement in `op`.**

_Okay. So for POs #1 and #3, it remembers the state before the call. But then it doesn't do anything? It just says the two state variables could change?_

**Right. That's because `op2` says nothing about what it does. There is no `post` or `ext` clause or `pure` qualifier. As declared, it can do anything it likes to the state.**

_But we can see it only updates `xv`?_

**By reading the body, yes. And we may be able to do that as the POG gets more sophsiticated. But for now, we depend on the operation declaration to state what it does. If there is no post/ext/pure, we assume it can do anything.**

_So we might think it could set `sv` to zero? Even though we know it can't?_

**At the moment, yes. This is an incremental step from an earlier POG that marked all the variables as "ambiguous". So the forall quantifier is better, because it will highlight cases where state changes can produce undefined results, like setting `sv` to zero.**

_Does `qc` catch that case then?_

**Let's try:**

```
> qc 1
PO #1, FAILED in 0.026s
Counterexample: xv = 0, $oldState = mk_Sigma(12, 0), sv = 0, a = 11 @PO line #5
----
(forall a:nat, mk_Sigma(sv, xv):Sigma &
  (let sv : nat = (a + 1) in
    ((a > 10) =>
      (let $oldState = mk_Sigma(sv, xv) in
        (forall sv:nat, xv:nat & -- Call to op2, could affect sv, xv
          sv <> 0)))))

```

**Yes it does :-)**

_Okay. So what should we do?_

**So this is telling us that callers of `op2` can't decide what it will do, and there is at least one case where setting `sv` to zero would cause problems. So we can add a `post` or `ext` clause to `op2` to make it more explicit.**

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
        (forall sv:nat, xv:nat & post_op2((a + 1), $oldState, mk_Sigma(sv, xv)) => -- Call to op2, could affect sv, xv
          sv <> 0)))))
```

**So you see the comment doesn't know what the `post_op2` does, but we know that sv is not changed.**

_And what does `qc` make of that now?_

**It says:**

```
> qc 1
PO #1, MAYBE in 0.795s
> 
```

_Ah, MAYBE again! So it's not saying it's definitely okay, but it can't find any holes in it now?_

**Exactly. So we can improve the postcondition of `op2` to make it safer for other operations to call it.**

_And the PO context doesn't say exactly what the operation does?_

**Well, it considers all of the possibilities (the `forall`), qualified by the postcondition (the call of `post_op`). If the postcondition was very explicit, there might only be one value that `xv` could have -- `sv + a`. In fact it would be simpler in a way to declare `op2` as an implicit operation defined only by its postcondition, at least while we are designing the model. The postcondition is still useful, and entirely defines what the operation does. This is the design approach in the original VDM method, in fact. All operations start as implicit definitions, only becoming concrete as the modelling progresses.**

```
	op2(a : nat)
	post sv = sv~ and xv = sv~ + a;
```

**The obligation you get is exactly the same, because it is being accessed via `post_op`. And `qc` can still analyse the obligation, because although `op2` is implicit, it is not being explicitly called from the PO.**

```
> qc 1
PO #1, MAYBE in 0.807s
>
```

_Ah! I see! I always wondered why implicit operations existed. That make a lot more sense now._

**Good! And I'll let you know if and when we improve the POG to analyse operation bodies to determine what state effects they have. It may sound trivial in cases like our example, but when operations call other operations, and when operation update state in nested loops, it can be a lot harder to work out.**

_One last thing...?_

**Go on.**

_What happens if operations return values, as well as updating state?_

**Ah yes, thanks for the reminder. Okay, so let's tweak our example lightly and just update a state variable via an operation call that returns a value, rather than the operation updating it:**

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

**So we update `sv` with the return value of `op2`. As far as we know, `op2` could also try to change state, but we set `sv` to the return value anyway. The important PO looks like this:**

```
Proof Obligation 1: (Unproved)
op: non-zero obligation in 'DEFAULT' (test.vdm) at line 10:17
(forall a:nat, mk_Sigma(sv):Sigma &
  (let $oldState = mk_Sigma(sv) in
    (forall sv:nat, $op2:nat & post_op2((a + 1), $op2, $oldState, mk_Sigma(sv)) => -- Call to op2, could affect sv, $op2
      (let sv : nat = $op2 in
        sv <> 0))))
```

_So... what's that `$op2`?_

**That's the return value from `op2`. So that is included in the "possible state changes" as a result of calling `op2`, and we know that it must take a `nat` value. But you see that it is immediately used to update `sv` before the final obligation.**

_Ah yes, so that "dollar value" is a temporary copy of the result, before it is used to update `sv`. And presumably, since the postcondition says that it must be greater than the `a` value passed in, the `post_op` call will enforce that?_

**Yes! So sv will be greater than `a + 1`, and since `a` is a `nat`, that must not be zero. So `qc` can't break it:**

```
> qc 1
PO #1, MAYBE in 1.229s
> 
```

_Good! And I suppose this extends to other cases?_

**Yes, you can call multiple operations in an expression, or pass operation values to other operations and so on. The POs get a little more complicated, but you can try them for yourself. The important thing is the principle: the PO quantifies over the "ambiguity" and then qualifies the possibilities with some sort of constraint. That's an important idea and we'll come across the same thing when we look at loops.**

_Okay, let's go [there next](Loop-Invariant-Annotations)_