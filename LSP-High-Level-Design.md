_I imagine the [LSP High Level Design](../blob/master/lsp/documentation/DesignSpec.pdf) is like the VDMJ HLD, but for something called LSP?_

**Exactly.**

_So you'd better explain what LSP is all about._

**It stands for the Language Server Protocol. It's a way for IDE front ends to communicate with a "server" that does all of the language processing, leaving the front end to worry about presenting a GUI without worrying about all the language details.**

_So this supports the IDEs, Eclipse and VSCode?_

**Just VSCode. Eclipse uses a different protocol called _XDebug_, or the _Debug Protocol (DBGP)_.**

_Is there an XDebug HLD somewhere?_

**There are a couple of documents you can look at for that, but really this is now a legacy protocol. There's a short [design](../blob/master/dbgp/documentation/DBGPDesign.pdf) and a [guide](../blob/master/dbgpc/documentation/DBGPGuide.pdf) for how to test it via the command line.**

_So LSP is much more important?_

**Yes, at the moment, LSP and DAP are the preferred way to use an IDE with VDMJ.**

_DAP?_

**That's a sort of complementary protocol to LSP, called the _Debug Adapter Protocol_. That allows you to run and debug "programs" that are managed by the server. In our case they are VDM specifications, of course.**

_So is there a DAP server too?_

**In a sense (it's a thread of the LSP server), but they are regarded as one component and covered in the same design.**

_Okay, so we're trying to keep this short, but can you tell us about what is in the LSP HLD?_

