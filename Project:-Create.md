## About Projects

A project is basically a directory that contains the following files and folders:

`Settings.xml`: an XML file that is used to configure the patch creation process, e.g. whether or not to create a repair patch, how to compress patches, ignored paths, BaseDownloadURL and etc.

`Versions`: you need to put each version of your app in a subdirectory of this folder. Subdirectory's name should be the same as the version's number. For example, if you have created the 1.0 version of your app, you should put its files inside `Versions\1.0\`. You don't need to delete a previous version's subdirectory after creating its patch

`Output`: generated patch files will be stored in this directory

`SelfPatcher`: **(IMPORTANT)** if this is a self patching app, you need to put your self patcher executable inside this directory, it will automatically be copied to each new version of your app. If you don't have a self patcher executable yet, [you should create one](Creating-Self-Patcher-Executable) now. To get the path of the self patcher executable in your app, call the [PatchUtils.GetDefaultSelfPatcherExecutablePath](Scripting-API-Utilities) function

`Other`: holds other utility files/folders. For example, it holds a *DownloadLinks.txt* file that can be used to quickly update the download links in the generated VersionInfo. If the project is created via the console app or the Unity plugin, there will also be an RSA key pair (*public.key* and *private.key*) that can be used to sign the generated VersionInfo and/or PatchInfo'es

## Creating a Project

### [Via the console app](About-the-Console-App)

Use the `Patcher project_create` command. It takes the following arguments:

- **projectRoot:** path of the directory that will hold the project's files and folders. This directory must be empty
- **silent:** (*optional*)(**_flag_**) progress will not be logged to the console

**Example:** `Patcher project_create -projectRoot="C:\MyProject"`

### Via Scripting API

**Namespace:** SimplePatchToolCore

```csharp
ProjectManager project = new ProjectManager( projectRoot );
project.CreateProject();
```

### [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

![unity-create-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/Images/editor-window.png)

Simply open the **Window-Simple Patch Tool** window, enter an empty directory's path and click **Create Project**.