This is an experimental, fork of the official [Pty4J](https://github.com/JetBrains/pty4j) that does **not** use JNA, PureJavaComm, Kotlin or SLF4J. Instead, it just requires Java 21 and uses a preview of the [Foreign Function and Memory API](https://docs.oracle.com/en/java/javase/21/core/foreign-function-and-memory-api.html).

This fork came about as I found Pty4J to be quite slow due to JNA use, taking up roughly 50% of all CPU time in my terminal emulator [Pretty](https://github.com/sshtools/pretty). In order to support bitmap graphics over the pty (for example using [Notcurses](https://notcurses.com/), the speed of the pty becomes way more important. It is hoped this experiment will give me a significant performance boost.

As well as performance increases afforded by FFM's faster bindings, a `fastRead()` method has been
been added to `PTYInputStream` that accepts a `MemorySegment`. This represents and provides access to a segment of off-heap memory, which may be created in the calling application and passed to Pty4J for reading data from the tty. The calling application may then read from this segment with no additional copies.

The other major improvement was to reduce the number of run-time dependencies to zero. This was mostly a natural result of having to re-implement supporting libraries such as [PureJavaComm](https://github.com/nyholku/purejavacomm/), and with JNA being replaced by FFMAPI. Along with many others, I have long suffered [this bug](https://github.com/JetBrains/pty4j/issues/105), that appears to be forgotten. This issue just goes away with this fork.  That left SFL4J, which has been replaced by `java.lang.System.Logger`, and Kotlin.

The removal of Kotlin may be more controversial. There were multiple reasons for this.

 * I personally am not very familiar with Kotlin, it is not something I use day to day. It was going to be hard enough to learn FFMAPI without having to learn another language to complete this task. 
 * The mixed language nature of this project did not work so well in my chosen IDE, Eclipse. I am aware there are Kotlin plugins but they did not work out-of-the-box for me with Java 21.
 * I see little reason for this slow change to Kotlin in the first place, particularly with the rapidly improving Java language. This introduces an entirely new language runtime just to provide a library with a very simple use case. It *looks* like maybe upstream will eventually rewrite the whole thing, I am not so sure as a consumer of this library I am on board with this.
 
If anyone can tell me *why* Kotlin (and SLF4J for that matter) are required for this project, please convince me! :)

**Pty4J21** continues to make use of the great upstream work by the folks at JetBrains in the various work-arounds and native parts required to get a PTY on Java, in fact these have not changed at all, and are still the same binaries. The public API also has not changed, but the Java side has had a fairly major re-write.  

The build was also recently changed to Kotlin. I am fine with that, but I cannot make it work with Java 21 and enabling preview features. Some weird error about operator ambiguity that I wasted too much time on. To make my life easier, a Maven POM has been added. This also lets me publish more easily to Maven Central and work in an environment I am way more familiar with.

Efforts will be made to keep this fork synchronized with upstream. It is likely most bug fixes would be applicable, but new features that turn up would be treated case by case. However, It is likely all but the simplest changes would require re-implementing.
