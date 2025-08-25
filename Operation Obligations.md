_You said that poerations add complexity to POs in VDM operations. Can you explain more about that?_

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

_Okay, see you soon._
