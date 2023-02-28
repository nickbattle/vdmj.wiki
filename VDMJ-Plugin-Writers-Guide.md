_A plugin sounds like something you can add to VDMJ. So the [VDMJ Plugin Writer's Guide](../blob/master/vdmj/documentation/PluginWritersGuide.pdf) explains that?_

**Basically, yes. A plugin here means an "Analysis Plugin". You can add plugins to command line VDMJ, or to the LSP server. There is a plugin guide for each.**

_And this one explains them for VDMJ command line?_

**Yes. The two types of plugin are logically the same, but the one in the LSP Server has to deal with JSON messages, whereas a VDMJ command line plugin can write directly to the console.**

_So should we talk about these two types separately, or can you cover them in one?_

**All of the basic ideas are common between the two, but there are some differences. Perhaps if I tell you about the differences here, then we can talk about the LSP plugins in more detail?**

_Sounds good._

**Well, as I said, the important difference about command line plugins is that they are not attempting to communicate via the LSP or DAP protocols, so they can usually just display messages on the console by printing them. That in turn means that some methods which get "responses" from plugins just get printable _VDMMessages_ from the command line, whereas these would be JSON message lists in the case of LSP.**

_Okay, that makes sense. Any other differences?_

**Well, the entire lifecycle is different from the command line, so the event handling is different.**

_Hold on, what's a lifecycle?_

**Imagine a sort of flow chart of what happens when. In command line VDMJ, you load your files, parse and check them, and then typically start an interpreter. That's a very simple lifecycle.**

_And it's different for LSP?_.

**Definitely. They start the same, loading files and checking them, but then in LSP you can start editing the files. That means that parsing and checking are not once-only things, but instead they can occur multiple times. Similarly you can add new files on the fly.**

_Ah, yes, I see. So the internals are different because of this?_

**Only slightly, but plugins for the command line can be much simpler because you know that the parse/check/init phase will only happen once. It also means that there are fewer types of event being sent in the command line world. There isn't an event for saving a file, for example.**

_Right. So command line plugins are easier to write?_

**I would say so, yes. The VDMJ Plugin Writer's Guide is smaller than the one for LSP plugins (16 pages, rather than 21)**

_Any other important differences?_

**I think those are the key ones. I can explain more about the whole area if we look at LSP plugins next.**

_Okay, let's do that [here](LSP-Plugin-Writers-Guide)._
