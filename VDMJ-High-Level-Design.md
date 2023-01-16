_So I can probably guess what the [VDMJ High Level Design](/vdmj/documentation/DesignSpec.pdf "High Level Design") is for, but can you explain it anyway?_

**It's a document that tries to explain the internal structure of the VDMJ tool, at a high level. So it describes the various Java packages and what they do, and it shows how the various parts fit together. But it doesn't describe lines of code, except for a few examples.**

_It sounds like this is only for people who want to work with the internals or to change VDMJ in some way?_

**Mostly, yes. There are a few areas discussed that would be useful to people writing extensions for VDMJ, but most of it is concerned with how VDMJ is written and why it was done that way.**

_So can you give us a quick overview of the sections?_

**Okay. So it starts with an overview of the Java package structure. That will help you to navigate around the sources. Hopefully the packages are fairly intuitive: `vdmj.lex` does lexical analysis; `vdmj.syntax` does syntax analysis; `vdmj.typechecker` does type checking.**

_Presumably it's not as easy as that?_

**Well, there are complications, yes. But it's not a fundamentally complicated system. I hope the design brings that out.**

_Okay, so what comes after the package overview?_

**It describes something called "class mapping" after that. It's an important part of the system, and quite unusual. In a nutshell, it means that the parser creates classes under `vdmj.ast`, but these are mapped into classes under `vdmj.tc` to perform type checking, and those in turn are mapped into classes under `vdmj.in` to run the interpreter.**

_There must be a good reason to do that?_

**Yes, it's based on what we learned from the Overture project. They took the original VDMJ sources and tried to implement the same thing using "visitors". That is a sensible thing to do - it means things are nicely separated - but it can also get very ugly when you can have a large number of different AST classes. So class mappping was introduced in VDMJ version 4 to try to solve those problems.**

_And does it work?_

**Yes, very nicely as it happens. There's a paper describing the principles and comparative measurements (see [9] in the doc).**

_Intriguing. Okay, I'll have a look at that. But what else is covered in the design document?_

**Section 2 goes through each of the packages mention in the overview, and describes them in a bit more detail. The most important classes in each package are explained and so on. Each section also has a "Comments" subheading, where I've added thoughts or reasons for unusual choices, or things we might do in future.**

_Right. So if I wanted to know about the interpreter, I could just go to that section?_

**That's an interesting case, because the interpreter involves the `vdmj.runtime`, `vdmj.scheduler` and `vdmj.values` packages, at least. But yes, in principle you can start with the major package for what you are interested in.**

