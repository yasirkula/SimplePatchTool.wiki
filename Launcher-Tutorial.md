In this tutorial, you'll create and test a launcher that can self patch itself in addition to patching and launching a main app. Launcher first checks if it is up-to-date (if not, self patches itself) and then checks if the main app is up-to-date (if not, patches it). If you don't provide a VersionInfo url for one of these patches, that patch will be skipped.

It is recommended that you complete the [Self Patching App Tutorial](Self-Patching-App-Tutorial) before starting this tutorial.

~~**Video tutorial:** https://www.youtube.com/watch?v=z5-5TJTN_7w~~ (legacy tutorial)

- see the [recommended project structure for launchers](Recommended-Project-Structure)
- open the [LauncherWinForms](https://github.com/yasirkula/SimplePatchTool/tree/master/Extras#launcherwinforms) project
- [generate versionInfoURL's](Generating-versionInfoURL) for the launcher and the main app and paste them to the **LAUNCHER_VERSIONINFO_URL** and **MAINAPP_VERSIONINFO_URL** constants of *LauncherWindow.cs*
- decide a **MAINAPP_SUBDIRECTORY** (let's say *MainApp*) and **MAINAPP_EXECUTABLE** (let's say *MainApp.exe*)
- if you want the launcher to fetch patch notes from a URL, paste the URL to **PATCH_NOTES_URL**
- [create a project for the launcher](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create)
- add `MainApp/` to the *IgnoredPaths* of the project's *Settings.xml* (also give it a meaningful `<Name>` like *Launcher*)
- as the launcher uses self patching, we need a self patcher executable: [create a self patcher executable](Creating-Self-Patcher-Executable) and put it inside the *SelfPatcher* directory of the project
- enter the name of the self patcher executable to the **SELF_PATCHER_EXECUTABLE** constant
- create a subdirectory called `1.0` inside the *Versions* directory of the project
- build LauncherWinForms and move the generated executables and libraries into the `1.0` subdirectory
- follow [these steps](Creating-Patches#a-using-projectmanager-recommended) to create a patch for the launcher, upload it to the server, update download links in VersionInfo and etc.
- you've created your launcher's first patch, awesome! Now let's generate a patch for the main app, as well
- [create another project](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create), this time for the main app
- create a subdirectory called `0.1` inside the *Versions* directory of the project
- build another one of your projects, name the executable as *MainApp.exe* and move the generated executables and libraries into the `0.1` subdirectory
- follow [the same steps](Creating-Patches#a-using-projectmanager-recommended) to create a patch for the main app (you are recommended to keep the launcher's and the main app's patch files in separate directories on the server for clarity)
- if you launch your launcher now, launcher should be able to detect the absence of the main app and prompt you to download/patch it (try not to launch the executable inside the `1.0` subdirectory because it will be used to create incremental patches later on, instead create a copy of that directory on some other location)
- after letting the launcher download the main app, try deleting a file from *MainApp* and hit the *Repair Game* button in the launcher to test repairing the main app
- make some changes to LauncherWinForms' user interface, rebuild it and move its files to another subdirectory called `1.1` inside the *Versions* directory of the launcher's project
- [create another patch](Creating-Patches#a-using-projectmanager-recommended) for the launcher
- if you launch the 1.0 version of the launcher now, you'll see that it'll detect the 1.1 update and prompt you to update itself to that version, well done!
- feel free to create a new version of the main app, as well