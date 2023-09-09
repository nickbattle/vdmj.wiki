_So QuickCheck sounds like something that won't take long to explain?_

**Well, the basics are pretty quick yes, but really the name really means that checks are performed quickly.**

_Okay, so what checks are we talking about here?_

**Right, well do you remember what a Proof Obligation is, sometimes called a "PO"?**

_Mmmm, yeah you did mention that, but... why don't you remind me?_

**Sure. We'll need an example to work with anyway, so let start with that. So imagine you had this very small specification, with just one function**

```
functions
    f: seq of nat * nat -> nat
    f(s, i) == s(i);
```
_That's pretty small. But it's also pointless, surely? Calling `f(s, 1)` is just the same as using `s(i)`?_

**Yes, it's just a simple example to show you what QuickCheck does. As you say, all this function does is return the ith element of the sequence passed in. So can you see anything wrong with this spec?**

_Well, not really. I mean, it just returns the ith element. It looks fine._

**So what would happen if I passed and empty sequence?**

_Ah yes, okay I see._

**Or if I passed a valid sequence, but an index of zero, or one beyond the end of the sequence?**

_Right, yeah okay, it would fail. But why don't the language tools tell me about this?_

**Well, the spec isn't "wrong" - it works perfectly if you use the function as intended. But if you aren't careful, there are problems. So really, the language is saying that this is perfectly acceptable, BUT you have an obligation to call the function with sensible arguments.**

_That's quite a big BUT there. We're building formally defined systems, so we can't depend on users "being careful", surely?_

**Absolutely not. So the tools tell you about this.**

_I thought you said they didn't?_

**The default type checking and so on doesn't raise this issue, because as I said, it "isn't wrong". But there is another level of checking that the tools do give you. In cases like this, the tools will produce "Proof Obligations" that effectively define what users of this function must guarantee.**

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
