In this tutorial, you'll create and test a launcher that can self patch itself in addition to patching and launching a main app. Launcher first checks if it is up-to-date (if not, self patches itself) and then checks if the main app is up-to-date (if not, patches it). If you don't provide a VersionInfo url for one of these patches, that patch will be skipped.

It is recommended that you complete the [Self Patching App Tutorial](Self-Patching-App-Tutorial) before starting this tutorial.

**Video tutorial:** https://www.youtube.com/watch?v=z5-5TJTN_7w

- [read these instructions to understand the recommended project structure for launchers](Recommended-Project-Structure)
- open the [LauncherWinForms](https://github.com/yasirkula/SimplePatchTool/tree/master/Extras#launcherwinforms) project
- [generate versionInfoURL's](Generating-versionInfoURL) for the launcher and the main app and paste them to the **LAUNCHER_VERSIONINFO_URL** and **MAINAPP_VERSIONINFO_URL** constants of *LauncherWindow.cs*
- decide a **MAINAPP_SUBDIRECTORY** (let's say *MainApp*) and **MAINAPP_EXECUTABLE** (let's say *MainApp.exe*)
- if you want the launcher to fetch patch notes from a URL, paste the URL to **PATCH_NOTES_URL**
- decide on where you'd like to put the self patcher executable at and fill **SELF_PATCHER_PATH** accordingly. The default and [the recommended way](Recommended-Project-Structure) is to put it inside a subdirectory called *SPPatcher*
- build the project and move the generated executables and libraries to an empty directory (let's say *LauncherBuild1*)
- [create a self patcher executable](Creating-Self-Patcher-Executable) and put it inside an empty subdirectory called *SPPatcher* inside *LauncherBuild1* (if you changed the value of *SELF_PATCHER_PATH*, then rename the subdirectory accordingly)
- build another project to another empty directory (let's say *MainAppBuild1*) and name the executable *MainApp.exe* (this directory will be our main app)
- create a text file called *IgnoredPaths.txt* and add `MainApp/` to it
- [create a patch for the launcher using *LauncherBuild1* directory as **-root** path and the path of *IgnoredPaths.txt* as **ignoredPaths**](Creating-Patches#via-unity-plugin)
- complete the [After Creating a New Patch](Creating-Patches#2-after-creating-a-new-patch) part, as well
- create another patch using *MainAppBuild1* as **root** path (which will be the main app's patch) and complete [After Creating a New Patch](Creating-Patches#2-after-creating-a-new-patch) part for it, as well (you are recommended to keep the launcher's and the main app's patch files in separate directories on the server for clarity)
- now create a copy of the *LauncherBuild1* directory and copy&paste the contents of *MainAppBuild1* into a subdirectory called *MainApp* inside it to test the launcher
- try deleting a file from *MainApp* and hit the *Repair Game* button in the launcher to repair the main app
- try creating newer versions of the launcher and/or the main app (see [Self Patching App Tutorial](Self-Patching-App-Tutorial) to learn the process) and verify that the old launcher correctly patches itself and/or the main app to the newest version(s)