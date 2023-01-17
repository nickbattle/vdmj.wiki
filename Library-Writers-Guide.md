_I'm guessing the [Library Writer's Guide](../blob/master/vdmj/documentation/LibraryGuide.pdf) is for people who want to write libraries?_

**Yes, that's right.**

_Is that a common thing to do?_

**No, actually it's quite rare. You might consider it if you had lots of VDM different specifications that had a common core of functions. Or you might consider writing a VDM library to call a specialised native Java library, so that other VDM writers can access it too. The guide has some more examples of things you can do with libraries.**

_Is it difficult to write a library?_

**No, not at all. You have to write methods in a particular way in Java and then match those as functions or operations in VDM using `is not yet specified` as the body. If you want a library to be used by VSCode, you also need to include a META-INF file in a particular format. But that's all.**

_And the standard libraries are the same?_

**Yes, exactly. So you can look at how they're written as a good example. The document just brings it all together. It isn't very large.**

_Then to use them, you just put them on the classpath, like annotations?_

**Exactly. It's easy!**

_Okay, thanks for that._
