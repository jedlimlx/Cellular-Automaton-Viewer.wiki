### CAViewer's Dependencies (no need to install)
* JavaFX for GUI
* JUnit for Unit Tests
* javatuples for tuples.

## Compiling from Source
CAViewer v2 uses Gradle as a build system.

To run the application without the executables, you will first need to install the JDK. <br>
Note that there is no need to install anything other than the JDK.

### Running the application
1. Run `gradlew build`
2. Run `gradlew run`

This is useful if you are modifying CAViewer.

### Cross-platform fat jar
1. Run `gradlew build --build-file build2.gradle`.

The jar will be generated in build/libs. This jar will be able to run on Linux, Mac and Windows provided that JRE / JDK 11 or higher are installed.

### Platform-dependent exectuable
1. Run `gradlew build`. <br>
2. Run `gradlew jpackage` <br>

Note that this requires JDK 14 or higher. <br>
Afterwards, the exectuable will be generated in build/jpackage.

#### Generating an installer
Changing *skipInstaller* from *false* to *true* in [build.gradle](https://github.com/jedlimlx/Cellular-Automaton-Viewer/blob/master/build.gradle) will generate an installer instead. <br>
On Windows, this will requires that you have the [WiX Toolset](https://wixtoolset.org/) installed.