_You mentioned external formats when we were talking about the [User Guide](User-Guide). So I assume the [External Format Guide](../blob/master/vdmj/documentation/ExternalFormatGuide.pdf) tells us more about that?_

**Yes. If you remember, the idea was that you could embed a VDM specification, or parts of one, in a document - perhaps an appendix in a Word document, or as part of a paper written in LaTeX.**

_Right, that's an interesting idea._

**It means that the specification is a _testable artifact_. And you only have one official source for the specification, which avoids the pitfall of having an updated document but an out of date model file.**

_We've all been there._

**Quite. So out of the box, VDMJ supports various formats - we call them 'external' formats. You can embed VDM in Word, LaTeX, ODF, markdown or AsciiDoc.**

_What's ODF?_

**The OpenDocument format. That's used by _LibreOffice_ and various other tools.**

_Ah okay. So why do we need an External Format Guide?_

**The guide is really about how to write new external format readers. I would have called it the External Format Reader Writer's Guide, but...**

_...yeah..._

**It's very simple. You just have to implement a Java interface, which includes a single method to "getText" the VDM source from the file. To start using your class, you set a Java resource or property that associates your class with a given filename extension, like `*.pdf`.**

_Sounds easy?_

**Yes, it should be. The more interesting thing is what you can use external readers for.**

_Reading more external formats?_

**Well, that yes. But you can also do much more interesting things, and there are some ideas listed in the guide.**

_Intriguing. Can you give us a hint?_

**For example, you could create an external reader for `*.database` files, then use the content of that file to open a database connection, query a few tables and suck out the data that you want, then return those results formatted as VDM `values`.**

_Woah! OK, I see, that's much more than simply extracting VDM from a document._

**That's right. It's really a way of generating arbitrary VDM source from another data source. That means that you can link a model with genuine data sources for simulations, rather than trying to "convert" data and possibly making errors.**

_I get it. That's really quite a powerful feature!_
