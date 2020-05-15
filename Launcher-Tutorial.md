![launcher](https://github.com/yasirkula/SimplePatchTool/blob/master/Images/launcher-winforms.png)

In this tutorial, you'll create a launcher that can update itself with self patching, in addition to patching and launching a separate main app. Launcher first checks if it is up-to-date (if not, updates itself with a self patcher) and then checks if the main app is up-to-date (if not, updates it directly, i.e. without using a self patcher). If you don't provide a VersionInfo url for one of these patches, that patch will be skipped.

It is recommended that you complete the [Self Patching App Tutorial](Self-Patching-App-Tutorial) before starting this tutorial.

~~**Video tutorial:** https://www.youtube.com/watch?v=z5-5TJTN_7w~~ (legacy tutorial)

- see the [recommended project structure for launchers](Recommended-Project-Structure)
- open the [LauncherWinForms](https://github.com/yasirkula/SimplePatchTool/tree/master/Extras) project
- [generate versionInfoURLs](Generating-versionInfoURL) for the launcher and the main app and paste them to the **LAUNCHER_VERSIONINFO_URL** and **MAINAPP_VERSIONINFO_URL** constants of *LauncherWindow.cs*
- decide a **MAINAPP_SUBDIRECTORY** (let's say *MainApp*) and **MAINAPP_EXECUTABLE** (let's say *MainApp.exe*)
- [create a project for the launcher](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create)
- add `MainApp/` to the *IgnoredPaths* of the project's *Settings.xml* (also give it a meaningful `<Name>` like *Launcher*)
- as the launcher uses self patching, we need a self patcher: [create a self patcher](Creating-Self-Patcher-Executable) and put it inside the *SelfPatcher* directory of the project
- enter the name of the self patcher's executable to the **SELF_PATCHER_EXECUTABLE** constant
- create a subdirectory called `1.0` inside the *Versions* folder of the project
- build LauncherWinForms and move the generated files into the `1.0` subdirectory
- follow [these steps](Creating-Patches) to create a patch (you can skip the *Prerequisites*)
- you've created your launcher's first patch, awesome! Now let's generate a patch for the main app, as well
- [create another project](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create), this time for the main app
- create a subdirectory called `0.1` inside the *Versions* folder of the project
- build another one of your projects, name the executable as *MainApp.exe* and move the generated files into the `0.1` subdirectory
- follow [the same steps](Creating-Patches) to create a patch for the main app (keep the launcher's and the main app's patch files in separate directories on the server)
- if you launch your launcher now, launcher should be able to detect the absence of the main app and prompt you to download/patch it (don't run the launcher inside the `1.0` subdirectory, that subdirectory will be used to create incremental patches later on, so we don't want its contents to be modified. Instead, create a copy of that subdirectory at some other location and run the launcher inside that directory)
- after letting the launcher download the main app, try deleting a file from *MainApp* and hit the *Repair Game* button in the launcher to test repairing the main app
- make some changes to LauncherWinForms' user interface, rebuild it and move its files to another subdirectory called `1.1` inside the *Versions* folder of the launcher's project
- [create another patch](Creating-Patches) for the launcher
- if you launch the version 1.0 of the launcher now, you'll see that it detects the 1.1 update and prompts you to update itself to that version, well done!
- feel free to create a new version of the main app, as well