1. If your project has a self patcher executable, then it is recommended that you put it and any of its dependencies inside a subdirectory called *SPPatcher* (determined by [PatchParameters.SELF_PATCHER_DIRECTORY](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolCore/Utilities/PatchParameters.cs)) in your application directory. SimplePatchTool will always patch the contents of this directory manually (i.e. it doesn't use the self patcher executable to patch that directory). This way, you'll be able to patch the self patcher executable itself. Also, you'll be able to call the [PatchUtils.GetDefaultSelfPatcherExecutablePath](Scripting-API-Utilities) function to retrieve the self patcher executable's path easily.

**NOTE:** while using [ProjectManager](About-Projects) to generate patches, putting your self patcher executable files to your project's *SelfPatcher* directory will make sure that these files get copied to the *SPPatcher* subdirectory of each new version of your app automatically.

2. If you are planning to update/launch the main app via a launcher app that can self patch itself, then you should first determine where you want the launcher to put the main app's files to (let's say inside a subdirectory called *MainApp*). In this case, while creating patch(es) for the launcher, you should add `MainApp/` to its ignored paths. This way, MainApp will not be seen as an obsolete directory while self patching the launcher and won't be deleted by mistake. Finally, while updating the main app via the launcher, you should use `{APPLICATION_DIRECTORY}\MainApp` as the root path of the SimplePatchTool instance.

So, here's how your builds should be structured:

```
LauncherProject/
├── Versions/
│   ├── 1.0/
│   │   ├── ...Launcher files and directories (v1)...
│   │   └── SPPatcher/ (Not needed if you are using ProjectManager)
│   │       └── ...Self patcher executable files and directories...
│   └── 2.0/
│       ├── ...Launcher files and directories (v2)...
│       └── SPPatcher/ (Not needed if you are using ProjectManager)
│           └── ...Self patcher executable files and directories...
└── SelfPatcher/ (If you are using ProjectManager to generate patches, SPPatcher directory will be created automatically for each new version in "Versions/" using the contents of this directory)
    └── ...Self patcher executable files and directories...

MainAppProject/
└── Versions/
    ├── 1.0/
    │   └── ...Main app files and directories (v1)...
    ├── 2.0/
    │   └── ...Main app files and directories (v2)...
    └── 3.0/
        └── ...Main app files and directories (v3)...
```

And here's how you should distribute your app to the clients:

```
LauncherRootPath/
├── ...Launcher files and directories (v2)...
├── SPPatcher/ (Optional, launcher can download the self patcher executable from the server while patching)
│   └── ...Self patcher executable files and directories...
└── MainApp/ (Optional, launcher can download the whole main app from the server while patching)
    └── ...Main app files and directories (v3)...
```

In conclusion:

- *(for self patching apps)* put the self patcher executable and any of its dependencies inside *SPPatcher* subdirectory
- *(for self patching launchers)* maintain two different patches: one for the launcher and one for the main app
  - add `MainApp/` to the ignored paths of the launcher's patch
- *(for self patching launchers)* inside your launcher, first check if a new version of the launcher is available. If so, patch it using self patching
- *(for launchers)* if launcher is up-to-date, check if a new version of the main app is available (using `{APPLICATION_DIRECTORY}\MainApp` as root path). If so, patch it without using self patching