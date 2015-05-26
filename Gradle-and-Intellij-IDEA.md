## Importing Your Project
Go to `Import Project`, navigate to the project folder and select the `build.gradle` file. 

Hit `OK`. In the next dialog, leave all settings as they are and hit `OK` again. Intellij IDEA will now import your project. 

This can take a while on the first time, as it downloads the Gradle wrapper and some dependencies.

### Common Problems

`Unsupported major.minor version 51.0` may occur on Mac OS X. If this is your first project using Intellij IDEA, make sure to define your JDK at the global level: see this [help page](https://www.jetbrains.com/idea/help/configuring-global-project-and-module-sdks.html#d2125997e12) to do so, or alternatively from the welcome screen go to `Configure -> Project Defaults -> Project Structure` then add your JDK in `Platform Settings -> SDKs`.  Otherwise, check out [this article by Serapth](http://www.gamefromscratch.com/post/2014/04/03/Troubleshooting-IntelliJLibGDXRoboVMGradle-issues-on-Mac-OS.aspx) detailing other possible causes and fixes for this issue (just be warned that it is not recommended to edit Intellij's Info.plist, as the app is digitally signed).

If you run into "Error:org.gradle.tooling.GradleConnectionException: Could not execute build using Gradle installation" check project structure ( Ctrl + Alt + Shift + S ) and add your java JDK to the Project SDK.

Make sure you are running Oracle's JDK version 8 or above.
