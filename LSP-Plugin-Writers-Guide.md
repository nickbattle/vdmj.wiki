_We talked about plugins for [VDMJ](VDMJ-Plugin-Writers-Guide), so I'm guessing an LSP plugin is the same idea in LSP. So the [LSP Plugin Writer's Guide](../blob/master/lsp/documentation/PluginWritersGuide.pdf) explains that?_

**Basically, yes. As with VDMJ, plugin here means an "Analysis Plugin".**

_This was also mentioned in the [VDMJ HLD](VDMJ-High-Level-Design), I think?_

**Well, that's part of it yes. The idea is that an "analysis" is a separate phase of processing that a VDM specification can be subject to. Some analyses are built-in, like the syntax and type checking; some are written externally and added as plugins in separate jars.**

_But didn't this have something to do with the _class mapping_ idea in the HLD?_

**That is true for the main analyses, like syntax, type checking, the interpreter and the PO generator. Those things have specialized AST classes that are mapped from somewhere else (ultimately, from the parser). But an analysis can work with the existing classes.**

_It might help if you could give me a realistic example?_

**Okay, so let's say that we have an idea of how to do some sophisticated checking that, say, enables complex VDM expressions to be simplified. That would be a useful thing to have, and it could perhaps provide hints as you were writing a specification.**

_So you'd package this into a plugin somehow?_

**Yes.**

_And it would be an analysis plugin?_

**Yes, because it's adding some sophisticated checking to your specification. But at the other end of the spectrum, an analysis plugin could just do a spell check of the variables or make recommendations about style.**

_Okay, so how does this fit with class mapping?_

**Well, a sophisticated analysis is much more likely to want its own specialized classes, mapped from somewhere else. A simple spell checker would not need to do that. I know it's a strange idea, but it is explained in this guide.**

_Okay, I'll live with that. So how is this guide structured?_

**It has four major sections, starting with the usual overview, though this one is important because it explains how plugins fit into the architecture of the [language server](LSP-High-Level-Design), and how they process events.**

_An event here would be... ?_

**It could be the user typing a key to change a file; or them saving a file; or starting the checking process etc. All of the possible events are listed in an appendix to the guide.**

_Okay. And what comes after the overview?_

**Various protocol exchanges are described, for how the IDE and the server/plugins react. The idea is to show people how the system usually works, so that they can see how they could hook into something to do their own processing.**

_Hook into?_

**Plugins register to handle various event types. So even if the main type check plugin is handling _CheckPrepareEvents_, yours can handle it too and use it to prepare for its own checking phase. Event subscribers are invoked in a well defined priority order.**

_Okay, that sounds useful. What's after that?_

**Section 3 goes into much more detail about how to write a plugin in Java. There is an example plugin in the "examples/lspplugin" folder of VDMJ, which you can play with to see what happens. The example includes all of the important things that you can do from a plugin, like creating a "code lens" and contributing a command to the interpreter console, as well as reacting to events and raising messages for display on the UI.**

_So it sounds like a plugin can really do a lot of things, they're not just background processes that you hardly notice._

**That's right. And note that all of the language processing is handled by plugins, even if they are built-in ones. They follow the same rules as externally written plugins. So, when you are typing and the UI displays syntax errors as you type, that is coming from the AST Plugin, which subscribes to the event that is sent when you type.**

_So a user plugin can be at least as powerful as the built-in plugins?_

**Exactly. In fact you can even _replace_ the built-in plugins if you want to provide (say) an more sophisticated typecheck. That's all described in the guide.**

_The more you think about this, the more ideas you get!_

**I know! So I added a few of them to section 4, to try to open people's minds to the awesome possibilities.**

_So have many people written plugins?_

**There are three important ones: there is a UML translation plugin, which VDM++ can use to display UML class diagrams; there is a [QuickCheck](Using-QuickCheck) plugin that verifies proof obligations; and there is an Isabelle translation in the works, which will convert a VDM-SL specification to Isabelle in order to do proof work.**

_I was expecting more?_

**Well, it's early days. The plugin architecture is still evolving. But it's probably the most exciting area of VDMJ for me, currently.**

_Because there are so many possibilities?_

**Exactly. If we make it really easy for researchers to build and share plugins, who knows where it will take us!**

_Cool. Well, thanks for going through that. I agree, it sounds awesome._


