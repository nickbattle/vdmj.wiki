_So there's a User Guide for VDMJ?_

**Yes. It's just over 50 pages.**

_That's way too long to read, unless it's really useful. So who should bother reading this?_

**Well, I take your point. It's long, but there is a lot to say. It's intended for people who want to work with the command line version of VDMJ. So it doesn't include anything about the IDEs, Eclipse or VSCode.**

_I imagine IDEs are much easier to use! So who would ever want to use the command line anyway?_

**The command line is lightweight, in terms of the load on your machine. Everything comes in a single 2.4Mb Java jar. That's really small and fast, so if you already have a specification, it is often the easiest way to run ad-hoc simulations. And of course you can run it from other scripts, which may also be useful.**

_OK, I see. So obviously I could read the User Guide for the details, but roughly what does the document tell me?_

**It starts by showing you all the command line options, for starting the tool. Some are mandatory, like the dialect of VDM to use; others are optional, like whether you want to start the interpreter or suppress warnings and so on.**

_And presumably I pass the names of the specification files that I want to use too?_

**Normally, yes. Though if you don't have any sources, you can still start an interpreter and evaluate expressions, which is perhaps useful when you first start using VDM.**

_Okay. And the VDM sources are just plain text files?_

**That's the default, yes. Though VDMJ can also extract VDM source from other formats, like LaTeX papers or Word documents.**

_That sounds strange. Why would anyone do that?_

**Imagine you had a Word document that described a project in plain English, with an Appendix that had a formal definition of various aspects, written in VDM. So you could print the document to read as normal, but you could also pass the same document to VDMJ and run simulations.**

_Oh yes, nice. And this is described in the User Guide?_

**Briefly, yes. Seven formats are supported, but the tool can be extended to add more, easily.**

_Okay, we can look at that later. But back to the User Guide. What else does it cover?_

**It explains that typechecking happens automatically, and that there are no options for that phase.**

_Okay._

**Then it shows you what options are available if you enter the interpreter.**

_Enter?_

**If you use the `-i` command line option, and there are no syntax or type errors, it will start an interactive session where you can evaluate expressions using the interpreter. So if you ask it to `print 1+1` it will say `= 2`. When you've finished your session, you can `quit` to leave the tool.**

_Right. But usually you wouldn't be doing basic arithmetic?_

**No, with a loaded specification you would typically run a test function, like `print runLifecycle()`. The `print` command is the simplest way to start an evaluation. There are lots of other commands you can use from the interpreter prompt though.**

_So, without listing them all, what sorts of other things can you do in the interpreter?_

**You can list the loaded files and modules; you can run traces; you can check files of assertions; you can run scripts of other commands; you can look at the environment and state data; you can re-initialize the specification; you can manage breakpoints; you can see how much of the specification has been covered by executions and save that as a document; you can reload the specification; or you can quit.**



