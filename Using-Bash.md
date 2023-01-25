It is possible to start VDMJ by running Java directly from a terminal, passing JVM options to set the classpath and so on. This does work, and for very specialized use this may be the best way to set the options required.

But for users who build VDMJ from the GitHub repository, the most common VDMJ launch options have been gathered into a 'bash' script which is distributed with VDMJ. So the first step would be to clone this GitHub repository; then you would `mvn clean install` to create the jars and install them locally. Then you can start using the bash script by linking to the repository version:
```
$ ls -l
lrwxrwxrwx 1 nick users  65 Nov 30  2020 vdmpp -> /vdmj-suite/vdmj/src/main/scripts/vdmsl.sh
lrwxrwxrwx 1 nick users  65 Nov 30  2020 vdmrt -> /vdmj-suite/vdmj/src/main/scripts/vdmsl.sh
lrwxrwxrwx 1 nick users  65 Nov 30  2020 vdmsl -> /vdmj-suite/vdmj/src/main/scripts/vdmsl.sh

$ vdmsl
Usage: vdmsl [--help|-?] [-P] [-A] <VM and VDMJ options>
-P use high precision VDMJ (4.5.0-P-SNAPSHOT)
-A use annotation libraries
Set $VDMJ_VMOPTS and/or $VDMJ_OPTS to set Java/tool options
Set $VDMJ_VERSION and $VDMJ_PVERSION to change versions
Set $VDMJ_ANNOTATIONS and/or $VDMJ_CLASSPATH for extensions
$

$ vdmsl -i test.vdmsl 
Parsed 1 module in 0.077 secs. No syntax errors
Type checked 1 module in 0.275 secs. No type errors
Initialized 1 module in 0.175 secs. 
Interpreter started
> p f(10)
= 3628800
Executed in 0.013 secs. 
> q
Bye
```
Although the script, under `<git>/vdmj/src/main/scripts` is called `vdmsl.sh`, it will start any dialect of VDM, using the filename of the script to set the dialect option. So typically, the script is "linked" (or copied) to three separate files, called `vdmsl`, `vdmpp` and `vdmrt`. The script includes jars from the local Maven repository (`$HOME/.m2/repository/etc`), so it expects a `mvn clean install` to have been executed.

By default, the script will run the latest version of VDMJ using the standard precision jar, including the standard library and cmd-plugins jars on the classpath. The high precision jar can be used by passing `-P` and the standard annotations can be added by passing `-A`.

If you want to add more jars to the classpath, or to run a version other than the latest, or you want to fix certain JVM or VDMJ options for all executions, there are several environment variables that you can set, as shown in the `--help` message. You might set these in your `.bashrc` file, for example. If you set `VDMJ_DEBUG=1` the script will dump the raw Java invocation before running it, so you can check the effect your options are making.
