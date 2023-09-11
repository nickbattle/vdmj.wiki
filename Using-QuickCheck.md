_So QuickCheck sounds like something that won't take long to explain?_

**Well, the basics are pretty quick yes, but the name really means that checks are performed quickly.**

_Okay, so what checks are we talking about here?_

**Do you remember what a _Proof Obligation_ is, sometimes called a "PO"?**

_Mmmm, yeah you did mention that, but... why don't you remind me?_

**Sure. We'll need an example to work with anyway, so let start with that. So imagine you had this very small specification, with just one function:**
```
functions
    f: seq of nat * nat -> nat
    f(s, i) == s(i);
```
_That's pretty small. But it's also pointless, surely? Calling `f(s, i)` is just the same as using `s(i)`?_

**Yes, it's just a simple example to show you how QuickCheck works. As you say, all this function does is return the i'th element of the sequence passed in. So can you see anything wrong with this spec?**

_Well... not really. I mean, it just returns the i'th element. It looks fine._

**So what would happen if I passed an empty sequence?**

_Ah yes, okay I see._

**Or if I passed a valid sequence, but an index of zero or one beyond the end of the sequence?**

_Right, yeah okay, it would fail. But why don't the language tools tell me about this?_

**Well, the spec "isn't wrong" - it works perfectly if you use the function as intended. But if you aren't careful, there are problems. So really, the tools are saying that this is perfectly acceptable, BUT you have an obligation to call the function with sensible arguments.**

_That's quite a big BUT there. We're building formally defined systems, so we can't depend on callers "being careful", surely?_

**Absolutely not. So the tools can tell you about this.**

_I thought you said they didn't?_

**The default parse and typecheck doesn't raise this issue, because as I said, it "isn't wrong". But there is another level of checking that the tools can give you. In cases like this, the tools can produce "Proof Obligations" that effectively define what callers of this function must guarantee.**

_You've mentioned the Proof Obligation Generator before, I remember._

**That's the one.**

_So what does a Proof Obligation look like?_

**Let's try with the example. You generate POs with the "pog" command:**
```
> pog
Generated 1 proof obligation:

Proof Obligation 1: (Unproved)
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat &
  i in set inds s)
```
_Alright, hold on... that's just a VDM-SL expression?_

**We like to eat our own dogfood. But can you see what it's saying?**

_So it's a boolean expression for a start..._

**True.**

_And it's saying that for every possible `seq of nat` and every possible `nat`, the latter is a valid index of the former. Okay, so yes, this is saying that every number is a valid index of every sequence... but that's rubbish, surely?_

**Or "false" as we call it, yes. There are _some_ sequences and natural numbers that work together, but it isn't generally true for all sequences and numbers.**

_So, hold on. This "PO" is just a VDM expression. I can see how it relates to the spec, but it doesn't call `f` to test it?_

**Right. It isn't like a unit test. It's an "obligation" on you that follows from the way you've written the function. So you must _prove_ that this obligation is met - sometimes we use the term "discharge", meaning to show that the obligation expression is always true.**

_But it isn't true, surely?_

**I agree. But how do you know?**

_Well, just look at it! It's saying that all numbers are valid indexes for all sequences. That's rubbish. 12345 isn't a valid index of [1,2] for example, and zero isn't a valid index of anything. So it's obviously false._

**Exactly. You know that the obligation isn't _provable_ because you can think of a _counterexample_. That's definitely a way to show that an obligation cannot be met or discharged or proved or whatever you want to call it.**

_Okay, so the PO generator will show you the obligations, and then you have to try to think of counterexamples?_

**Well, that works for a simple example like this. But a spec doesn't have to get much more complicated before its POs are much harder to understand and discharge.**

_But can't the tools do that for me?_

**Sometimes, yes. That is what QuickCheck does. It tries to quickly find counterexamples to Proof Obligations.**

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

**Yes, you can actually use `quickcheck` if you enjoy typing, but... we're trying to be quick here.**

_So hold on, let me try to understand what it's saying. The PO "failed" - that's failed to verify in some way, I guess - and the counterexample is shown as a value for `i` and `s`. Those are from the `forall` at the start of the PO. And sure enough, `i` is not in the set `inds s`. Brilliant!_

**Right, so we quickly identified a problem. But what should we do about it?**

_Why do we have to do anything about it?_

**If you leave it as it stands, and someone calls this function without meeting this obligation (and nothing is forcing them to), the specification will give undefined behaviour (in the real world, the system will crash). So until this is fixed, you're depending on human beings being careful. That's not good!**

_Yeah, okay I get that. So we have to tweak the spec somehow?_

**Yes, but how?**

_Hmmm. Well, that PO will never be true, so we have to change the spec so that it doesn't generate this PO, or perhaps doesn't generate any POs?_

**Basically, yes that's right. Either we have to tweak the spec so that it generates a PO that is always true, or so that there are simply no obligations placed on us. That will then have "tightened" the specification to the point where we are sure that it will always do what we expect, instead of giving undefined behaviour for some inputs. As you said before, this is a formal specification, so it should be well defined.**

_So what can we tweak to fix this?_

**In cases like this, the problem is because the arguments passed to the function are not sufficiently constrained to guarantee what the function does. They're too loose, in a sense.**

_So we can tighten them?_

**Of course. Any ideas how?**

_Hmm. One thing I thought of when you mentioned passing zero. The index to a sequence in VDM starts at 1. So really the `i` parameter ought to be a `nat1`. Would that be enough?_

**Let's try that. Here's the new obligation and `qc` result...**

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
_Ah okay, so I see that the `i` is now a `nat1`, but it's just switched the counterexample from 0 to 5. Why 5??_

**Yeah, it looks arbitrary. It's because `qc` is using a random strategy to try to find counterexamples. You'll get a different small number every time you try it, unless you seed the random generator. It isn't completely random, but as long as it finds _any_ counterexample that causes the PO to fail, that is good enough.**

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
PO #1, MAYBE in 0.027s
>
```
_LOL, well I suppose "MAYBE" is an improvement. But what does that mean?_

**Maybe means that it couldn't find any counterexamples.**

_But if there are no counterexamples, it must always be true, surely?_

**It only means it couldn't _find_ any counterexamples. Maybe they exist, but it couldn't find one _quickly_.**

_Hmmm. I was hoping we could prove things. That's an important part of using formal specification, right?_

**Yes, if you want very high confidence in your specification, you need to prove its obligations. But that is a non-trivial process in general. The QuickCheck tool is trying to quickly catch the "stupid cases" where you have missed a check or a precondition and so on. That helps improve specifications, but a QuickCheck "MAYBE" is not the same as a proof. It's necessary, but not sufficient.**

_So `qc` can't really prove anything?_

**It can definitely _disprove_ POs. But there are also some cases where it can prove POs. For example when POs follow very simple patterns which are known always to be true, or if you have finite types, where it can check every possible value, or if the PO starts with "exists" rather than "forall", then one value is proof of existence.**

**So for example, if I wrap the `s(i)` result in a test, like `if i in set inds s then s(i) else 0`, you get the following:**
```
> pog
Generated 1 proof obligation:

Proof Obligation 1: (Trivial by x in set s => x in set s)
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:40
(forall s:seq of (nat), i:nat1 &
  ((i in set (inds s)) =>
    i in set inds s))

> qc
PO #1, TRIVIAL by x in set s => x in set s
> 
```
**You can see the PO says, "if the index works, the index works". Well duh, of course that's true, so the PO is "trivially" proved.**

_So why didn't that work with that clause in the precondition?_

**That's because the precondition uses `pre_f(s, i)` as the test in the PO. So `qc` can't quickly tell that matches the simple pattern. A more powerful proof engine would be able to do that though.**

_And you said that finite types could be checked exhaustively? Does that lead to a proof?_

**Yes! It works when your Proof Obligation _only_ uses finite types, which may be rare, and the size of the type must be less that 100,000 by default. But sometimes it can prove these POs. For example, imagine a function like this:**
```
functions
	f: set of set of bool -> nat1
	f(s) ==
		if s = {}
		then 999
		else card s;

> pog
Generated 1 proof obligation:

Proof Obligation 1: (Unproved)
f: subtype obligation in 'DEFAULT' (test.vdm) at line 2:5
(forall s:set of (set of (bool)) &
  (if (s = {}) then 999 else (card s)) > 0)

> qc
PO #1, PROVED in 0.011s
> 
```
**Admittedly that is a contrived example, but you see that the obligation says that the body of the function must produce a `nat1` for all sets of sets of booleans. But that is a finite type (there are 16 members of the type), so it can easily try them all. And since there are no counterexamples found, and every value was tried, the PO must be "PROVED" as you see.**

_Okay, so QuickCheck is small and fast and tries to help find problems, but ultimately for complex cases you need more powerful tools?_

**Exactly. Though we can keep improving `qc` to try more and more strategies, to find as many problems as we can. Ultimately, we can write a strategy that calls out to a more powerful solver.**

_What's a strategy?_

**Internally, `qc` uses several _strategies_ to find counterexamples. There are four of them built into the tool, which you can see with `-help`:**
```
> qc -help
Usage: quickcheck [-?|-help][-p <strategy>]* [-<strategy:option>]* [<PO numbers/ranges>]
Enabled strategies:
  search (no options)
  random [-random:size <size>][-random:seed <seed>]
  finite [-finite:size <size>]
Disabled strategies (add with -p <name>):
  fixed [-fixed:file <file> | -fixed:create <file>][-fixed:size <size>]
>
```
**So that shows the general usage, and that there are three enabled strategies ("search", "random" and "finite") and one disabled one ("fixed"). More strategies can be added as plugins.**

_Why would you disable a strategy?_

**You might choose to disable strategies that are very specialized or expensive to run, or if they more or less duplicate an enabled one. For example, the "random" strategy chooses moderately random numbers for a `nat1`; the "fixed" strategy chooses 1, 2, 3, ... Those are very similar, so the fixed one is disabled by default, as it is more complex to configure. If they were both enabled, it would still work but it would not be as quick.**

_Okay, I see. What does the "search" strategy do?_

**It takes a different approach. Instead of generating lots of values for each forall binding, it searches the body of the PO expression, looking for boolean checks that it might be able to violate. So if the PO has `x <> 0`, it will try setting `x` to zero, naively. There are a dozen or more of these cases that it can violate easily, without complex analysis.**

_Okay, I see how that could work. What about "finite"?_

**That one works for finite types - like `set of bool` or `<A>|<B>|<C>` that have a finite number of values. In these cases, if the type is small enough, we can enumerate all of the possible values, rather that selecting just a few as the other strategies do.**

_And what do those extra options do, like `-random:size`?_

**The `size` option sets the number of values to generate. Sizes usually default to a small number like 20, so that the tool is quick. But if you want to really chew on a particular PO, you could increase this to (say) 10000 values or more. For example:**
```
> qc -random:size 10000
PO #1, FAILED in 2.785s: Counterexample: i = 9, s = []
----
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat1 &
  i in set inds s)

> qc
PO #1, FAILED in 0.001s: Counterexample: i = 6, s = []
----
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat1 &
  i in set inds s)

> 
```
**So you see here that the 10000 value run took 2.785 seconds to get the same result as the default, which worked in a millisecond. This is because it had to expand all 10000 values _first_, and then try them. But if the default settings don't find a counterexample, it may be worth trying a larger size like this, if you have time.**

_Hmm, so using a larger size is more likely to find a counterexample, but it will take longer?_

**Exactly.**

_I can guess what `-random:seed` does, but what are the `-fixed:create` and `-fixed:file` options for?_

**The idea is that the fixed strategy uses fixed values for each type, hence the name. It will use sensible fixed values by default, but it is possible to use your own fixed values, as VDM-SL set expressions. This may help with very specialized cases, especially with complex types. You can probably imagine that an auto-generated record value, with a dozen fields, would be nonsense (albeit legal). So for cases like this, you can create a file with your own sensible values.**

_Ah! So that's what the `-fixed:create` does?_

**Yes. You can either give it a filename argument or use the default, which is "ranges.qc" in the current directory.**

_Can we try that?_

**Sure...**
```
> qc -p fixed -fixed:create
Created 2 default ranges in ranges.qc. Check them! Then run 'qc'
>

$ cat ranges.qc
-- in 'DEFAULT' (test.vdm) at line 3:16
s:seq of (nat) = 20;
-- in 'DEFAULT' (test.vdm) at line 3:16
i:nat1 = 20;
$
```
_Okay wait, why is that `-p fixed` there?_

**Remember, the "fixed" strategy is disabled by default. So the `-p fixed` enables it for this run, and disables all the others. If you want (say) "fixed" and "search" you would need to include two `-p` options.**

_I see. And I can see you've listed the "ranges.qc" file, but I was expecting to see VDM values?_

**But if you look at the `-fixed:create` output, it says it created two _default_ values in the ranges.qc file, _which you should check_. If you just use a number like "20", it will generate 20 values internally. But you can use explicit VDM set expressions instead. So for example, I can change the file to be...**
```
-- in 'DEFAULT' (test.vdm) at line 3:16
s:seq of (nat) = { [a, b, c] | a, b, c in set {1, ..., 10} };
-- in 'DEFAULT' (test.vdm) at line 3:16
i:nat1 = {1, ..., 100};

> qc -p fixed
Using ranges file ranges.qc
Expanding 2 ranges: ..
Ranges expanded in 0.123s
PO #1, FAILED in 0.054s: Counterexample: i = 4, s = [1, 1, 10]
----
f: sequence apply obligation in 'DEFAULT' (test.vdm) at line 3:16
(forall s:seq of (nat), i:nat1 &
  i in set inds s)
```

**Note that we need the `-p fixed` to enable the strategy as before, but the filename defaults to "ranges.qc". We could use `-fixed:file` to use a different ranges file. So you could have a collection of specialized range files to focus on certain subsets of the POs.**

_Okay, that makes sense. And you can also give specific PO numbers to `qc`?_

**Yes, after the other options. By default, it will check all of the POs in the current module or class. But you can use special range files for subsets of POs and then check them by passing the PO number(s). You can give an inclusive range of PO numbers with a hyphen, like `100 - 120`.**

_That could still get a bit tedious?_

**That's why we have the `script` command, remember? So you can put all of these `qc` commands into a script and execute them easily.**

_Cool! So is there anything else I should know about QuickCheck?_

**One point is that it can't process all POs. In particular, POs generated from operations and statements tend not to be processable. You can still run `qc`, but those POs will show a status of "UNCHECKED".**

_Is that a work in progress?_

**Yes, though it's difficult - specifications with state are harder to reason about.**

_Okay. Anything else?_

**You will find that some POs use existential quantifiers ("exists") rather than universal ones ("forall"). The difference here is that when the obligation fails to check, it means we couldn't find values that met the "exists", so there is no counterexample as such. For example:**
```
types
	T = nat
	inv x == x < 10 and x > 10;

> pog
Generated 2 proof obligations:

Proof Obligation 1: (Unproved)
T: total function obligation in 'DEFAULT' (test.vdm) at line 3:21
(forall x:nat &
  is_(inv_T(x), bool))

Proof Obligation 2: (Unproved)
T: invariant satisfiability obligation in 'DEFAULT' (test.vdm) at line 2:5
exists x : nat & ((x < 10) and (x > 10))

> qc
PO #1, MAYBE in 0.004s
PO #2, FAILED in 0.002s: No counterexample
x:nat = [10, 10, 8, 17, 9, 18, 4, 41, 36, 22... (19 values)]
----
T: invariant satisfiability obligation in 'DEFAULT' (test.vdm) at line 2:5
exists x : nat & ((x < 10) and (x > 10))
```
**Notice that the `T` type has an absurd invariant, which cannot be met. So the satisfiability obligation, which requires there to be at least one value that meets the invariant, fails. It shows "No counterexample", but it lists some of the values that it tried. Remember, similar to "MAYBE", this is not the same as proved or disproved; it just means it could not _find_ any values that worked - there might be some.**

_Okay, I see the difference here. Why are there two values of 10 at the start of the list?_

**Well spotted! Those are coming from the "search" strategy. It sees the two comparisons in the invariant, both of which fail if x = 10. So it adds them both to the list. It's actually quicker to try everything than it is to weed out the duplicates in a set, especially when the sets get very large!**

_Right. Is there anything else I should know?_

**You may also very rarely find that the evaluation of the PO with some particular values produces a runtime error _in the PO itself_. This is rare, but it can happen. In that case, you will get a normal VDMJ stack trace, as well as a listing of the bindings and the PO, like the exists case above. That is to help you work out why the PO itself is failing, which usually indicates an underlying issue in your spec.**

_Okay, anything else?_

**One point to remember is that, if you're changing your specification, the PO numbers will change. This could be annoying if you have prepared scripts with `qc` commands for specific PO numbers. We're looking at ways to specify, say, "all the POs in this list of functions", which would be more stable (until you rename the functions!). You can see the problem.**

_Yes, tricky to fix that one. Anything else?_

**I think that's about it. I should probably add a description of how to write your own QuickCheck strategy at some point, but that's an advanced topic :-)**

_Well, if I get any strategy ideas, I'll let you know!_
