_So you said that QuickCheck is useful to catch the "stupid cases" and it may claim that some obligations are `PROVABLE`, but it can't actually claim proof. You need a prover for that?_

**That's right. [QuickCheck](Using-QuickCheck) is not a prover/solver. But if it claims that an obligation is `PROVABLE`, it means we think that a proof should be easy to find, using a prover/solver.**

_But we don't have one for VDMJ?_

**We don't have full proof support yet, unfortunately. But there are some experimental tools that are trying to integrate VDMJ with SMT solver technology.**

_So it's only partial support at the moment?_

**It's extremely limited. But you can prove some very basic obligations, like the ones that we were looking at with QuickCheck.**

_Can you show me?_

**Of course. If you remember, we had a simple function that indexed a sequence. We added a precondition to check that the index was within range, and QuickCheck gave us a `MAYBE` result.**

```
> pog
Generated 1 proof obligation:

Proof Obligation 1: (Unproved)
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat1 & pre_f(s, i) =>
  i in set inds s)

> qc
PO #1, MAYBE in 0.001s
>
```

**I explained that the `MAYBE` meant that it couldn't find any counterexamples, but that it wasn't the same as proving that there are none. If we run this through a prover though, it says the following:**

```
> smt 1
PO #1, PROVED in 0.015s
>

> smt -?
Usage: smt [-v][-<solver>] <PO#> [<PO#>...]
>
```

_So it's `PROVED` now, not `MAYBE`?_

**Exactly. The `smt` tool has translated the proof obligation and part of the specification into a language called `SMT-LIB` and then submitted that to a solver called [`Z3`](https://microsoft.github.io/z3guide/). The solver is able to look at the obligation more deeply than QuickCheck, and conclude that there are definitely no counterexamples. Hence the obligation is always true, which is the proof that we really want.**

_And presumably the `PROVABLE` cases we had before are provable now too?_

**Yes, hopefully! So if I add the `if i in set inds s then s(i) else 0` clause, that generates a `PROVABLE` from QuickCheck, which we can now prove:**

```
Proof Obligation 2: (Unproved)
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:40
(forall s:seq of nat, i:nat & pre_f(s, i) =>
  ((i in set (inds s)) =>
    i in set inds s))

> qc 2
PO #2, PROVABLE by trivial i in set (inds s) in 0.002s
>

> smt 2
PO #2, PROVED in 0.005s
> 
```

_And the prover will be able to find counterexamples, if obligations are not provable?_

**Yes, that's right. For example, if we trim our example back to the original, where the body is simply `s(i)`, then the solver will produce an obvious counterexample:**

```
> pog
Generated 1 proof obligation:

Proof Obligation 1: (Unproved)
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of nat, i:nat &
  i in set inds s)

> smt 1
PO #1, FAILED in 0.013s
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of nat, i:nat &
  i in set inds s)
---- Counterexample:
s = []
i = 1

> 
```

_So... an obvious question, but why would anyone bother with QuickCheck, if obligations can be proved or disproved by the SMT solver?_

**Well, firstly because the current VDM coverage of the solver is very limited. This will improve over time, but after the easy translations have been made, the remainder get progressively harder to do. The second reason is to do with performance. Although the examples given here are trivial and are solved or failed very quickly, in general a solver is doing much more work than QuickCheck and takes longer. So we expect a typical workflow to use QuickCheck to do bulk checking for counterexamples, and then the `PROVBLE` and `MAYBE` cases can be handed to the SMT solver for deeper consideration.**

_Can the solver produce a `MAYBE`, or is it always proved or disproved?_

**Yes, if the obligation is very complicated, or if it uses a "theory" which the solver isn't very good at, then it may produce a `MAYBE` result. It has the same meaning as in QuickCheck, roughly "I tried, but I couldn't work out if this was true or false."**

_That's quite surprising. I mean, aren't solvers supposed to be powerful tools?_

**They definitely are very powerful! But the simple fact is that, in general, the problem of determining the truth or falsehood of an obligation is very difficult. Simple cases are easy, of course. But it doesn't take much to overwhelm them.**

_You said "them", as though there are multiple solvers available?_

**That's right. The "smt" tool knows about two, called Z3 and CVC5, but there are others. By default it uses Z3, but you can choose the solver to use with a command line option. So if (say) Z3 gives you a `MAYBE`, you can try CVC5.**

```
> smt -z3 2
PO #2, PROVED in 0.006s
> smt -cvc5 2
PO #2, PROVED in 0.003s
> smt -xyz 2
Failed to execute solver: Unknown solver type: xyz
> 
```

_Those solvers aren't part of VDMJ, so presumably you have to install them yourself, somehow?_

**Right. VDMJ will launch the solver as a stand alone process. So you have to install Z3 and/or CVC5 on your machine such that the commands "z3" and/or "cvc5" are available on the default path. VDMJ will then start a child process and commmunicate with it to send the SMT-LIB description to solve and get the result.**

_Okay. And what happens if an obligation includes something that the tool cannot yet handle?_

**The proof attempt stops and it gives you some indication of what VDM expression caused the problem. For example:**

```
Proof Obligation 1: (Unproved)
f; pre_f: total function obligation in 'DEFAULT' (test.vdm) at line 4:11
(forall s:seq of nat, i:nat &
  is_(pre_f(s, i), bool))

> smt 1
Failed to execute solver: No expansion for TCIsExpression
> 
```

