_So QuickCheck sounds like something that won't take long to explain?_

**Well, the basics are pretty quick yes, but really the name really means that checks are performed quickly.**

_Okay, so what checks are we talking about here?_

**Do you remember what a Proof Obligation is, sometimes called a "PO"?**

_Mmmm, yeah you did mention that, but... why don't you remind me?_

**Sure. We'll need an example to work with anyway, so let start with that. So imagine you had this very small specification, with just one function**

```
functions
    f: seq of nat * nat -> nat
    f(s, i) == s(i);
```
_That's pretty small. But it's also pointless, surely? Calling `f(s, i)` is just the same as using `s(i)`?_

**Yes, it's just a simple example to show you what QuickCheck does. As you say, all this function does is return the ith element of the sequence passed in. So can you see anything wrong with this spec?**

_Well, not really. I mean, it just returns the ith element. It looks fine._

**So what would happen if I passed and empty sequence?**

_Ah yes, okay I see._

**Or if I passed a valid sequence, but an index of zero or one beyond the end of the sequence?**

_Right, yeah okay, it would fail. But why don't the language tools tell me about this?_

**Well, the spec "isn't wrong" - it works perfectly if you use the function as intended. But if you aren't careful, there are problems. So really, the tools are saying that this is perfectly acceptable, BUT you have an obligation to call the function with sensible arguments.**

_That's quite a big BUT there. We're building formally defined systems, so we can't depend on users "being careful", surely?_

**Absolutely not. So the tools tell you about this.**

_I thought you said they didn't?_

**The default type checking and so on doesn't raise this issue, because as I said, it "isn't wrong". But there is another level of checking that the tools do give you. In cases like this, the tools will produce "Proof Obligations" that effectively define what callers of this function must guarantee.**

_You've mentioned the Proof Obligation Generator before, I remember._

**That's the one.**

_So what does a Proof Obligation look like?_

**Let's try with the example:**
```
> pog
Generated 1 proof obligation:

Proof Obligation 1: (Unproved)
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat &
  i in set inds s)
```
_Alright, hold on... that's just a VDM-SL expression?_

**We like to eat our own dogfood. But what is it saying?**

_So it's a boolean expression for a start..._

**True.**

_And it's saying that for every possible `seq of nat` and every possible `nat`, the latter is a valid index of the former. Okay, so yes, this is saying that every number is a valid index of every sequence... but that's rubbish, surely?_

**Or "false" as we call it, yes. There are _some_ sequences and natural numbers that work, but it isn't true for all sequences and numbers.**

_So, hold on. This "PO" is just a VDM expression. I can see how it relates to the spec, but it doesn't call `f` to test it?_

**Right. It isn't like a unit test. It's an "obligation" on you that follows from the way you've written the function. So you must _prove_ that this obligation is met - sometimes we use the term "discharged", meaning that the obligation expression is shown to be always true.**

_But it isn't true, surely?_

**I agree. But how do you know?**

_Well, just look at it. It's saying that all numbers are valid indexes for all sequences. That's rubbish. 12345 isn't a valid index of [1,2] for example, and zero isn't a valid index of anything. So it's obviously false._

**Exactly. You know that the obligation isn't _provable_ because you can think of a _counterexample_. That's definitely a way to show that an obligation cannot be met or discharged or proved or whatever you want to say.**

_Okay, so the PO generator will show you the obligations, and then you have to try to think of counterexamples?_

**Well, that works for a simple example like this. But a spec doesn't have to get much more complicated before its POs are much harder to understand and discharge.**

_But can't the tools do that for me?_

**Sometimes, yes. This is what QuickCheck does. It tries to quickly find counterexamples to a list of Proof Obligations.**

_Ah! Yes, I see. So could QuickCheck find a counterexample here?_

**Let's try:**
```
> qc
PO #1, FAILED in 0.001s: Counterexample: i = 0, s = []
----
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat &
  i in set inds s)
```
_Wow, that's quick!_

**It's a very very small example, but yes, it is trying to take no more than a few seconds to find a counterexample.**

_And `qc` just means QuickCheck?_

**Yes, you can actually call it `quickcheck` if you enjoy typing, but... we're trying to be quick here.**

_So hold on, let me try to understand what it's saying. The PO "failed" - that's failed to verify in some way, I guess - and the counterexample is shown as a value for `i` and `s`. Those are from the `forall` at the start of the PO. And sure enough, `i` is not in the set `inds s`. Brilliant!_

**Right, so we quickly identified a problem. But what should we do about it?**

_Hmmm. Well, that PO will never be true, so we have to change the spec so that it doesn't generate this PO, or perhaps doesn't generate any POs?_

**Basically, yes. Either we have to tweak the spec so that it generates a PO that is always true, or ideally so that there are simply no obligations placed on us. That will then have "tightened" the specification to the point where we are sure that it will always do what we expect, instead of giving undefined behaviour for some inputs. As you said before, this is a formal specification, so it should be well defined.**

_So what can we tweak to fix this?_

**In cases like this, the problem is because the arguments passed to the function are not sufficiently constrained to guarantee what the function does. They're too loose, in a sense.**

_So we can tighten them?_

**Of course. Any ideas how?**

_Hmm. One thing I thought of when you mentioned passing zero. The index to a sequence in VDM starts at 1. So really the `i` parameter ought to be a `nat1`. Would that be enough?_

**Let's try that! Here's the new obligation and `qc` result...**

```
> pog
Generated 1 proof obligation:

Proof Obligation 1: (Unproved)
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat1 &
  i in set inds s)

> qc
PO #1, FAILED in 0.003s: Counterexample: i = 5, s = []
----
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat1 &
  i in set inds s)

> 
```
_Ah okay, so I see that the `i` is now a `nat1`, but it's just switched the counterexample from 0 to 5. Why five??_

**Yeah, it looks strange. It's because `qc` is using a random strategy to try to find counterexamples. It isn't completely random, but as long as it find _any_ counterexample that causes the PO to fail, that is good enough.**

_Okay. But we're still not done fixing the spec then? We still have to fix that obligation?_

**Yes. Any more ideas how?**

_All I can think of is spelling it out... adding a precondition that says the index matches the sequence?_

**Okay let's try that... I'll add a precondition that says `i in set inds s`**

```
> pog
Generated 1 proof obligation:

Proof Obligation 1: (Unproved)
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat1 & pre_f(s, i) =>
  i in set inds s)

> qc
PO #1, PASSED in 0.027s
>
```
_Bingo! Obligation proved!!_

**Err... no, I'm afraid not.**

_But it says PASSED?_

**Yes, that means that it couldn't find any counterexamples.**

_But if there are no counterexamples, it must always be true, surely?_

**It only means it couldn't FIND any counterexamples. Maybe they exist. But it couldn't find one _quickly_.**

