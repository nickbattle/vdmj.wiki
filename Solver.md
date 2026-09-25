_So you said that QuickCheck is useful to catch the "stupid cases" and it may claim that some obligations are `PROVABLE`, but it can't actually claim proof. You need a prover for that?_

**That's right. QuickCheck is not a prover/solver. But if we claim an obligation is `PROVABLE` it means we think that a proof should be easy to find, using a prover/solver.**

_But we don't have one for VDM?_

**We don't have full proof support in VDMJ yet, no. But there are some experimental tools that are heading that way.**

_So it's only partial support at the moment?_

**It's extremely limited, yes. But you can prove some very basic obligations, like the ones that we were looking at with QuickCheck.**

_Can we try it?_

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

_So it's `PROVED`, not `MAYBE` this time?_

**Exactly. The `smt` tool has translated the proof obligation and part of the specification into a language called `SMT-LIB` and then submitted that to a solver, called `z3`. The solver is able to look at the obligation more deeply than QuickCheck, and conclude that there are definitely no counterexamples. Hence the obligation is always true, which is the proof that we really want.**

_And presumably the `PROVABLE` cases we had before are provable now?_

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
