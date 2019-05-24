To create a patch for e.g. version 1.1.0 of your app, you should create a new subdirectory inside the project's *Versions* directory named `1.1.0` and copy/move your app's files and folders inside this subdirectory.

If you'd like to customize how your patch will be created, now is the time to edit your project's *Settings.xml*. Then, you can create the patch as follows:

**NOTE:** after generating a patch, the patch files will be located inside the project's *Output* directory.

## [Via the console app](About-the-Console-App)

Use the `Patcher project_generate_patch` command. It takes the following arguments:

- **projectRoot:** path of the project's directory
- **silent:** (*optional*)(**_flag_**) progress will not be logged to the console

**Example:** `Patcher project_generate_patch -projectRoot="C:\MyProject"`

## Via Scripting API

**Namespace:** SimplePatchToolCore

### Creating ProjectManager

`public ProjectManager( string projectRoot )`: creates a new ProjectManager instance. It takes the path of the project directory as parameter

### Configuring ProjectManager

`ProjectManager SilentMode( bool silent )`: sets whether or not ProjectManager should log anything

### Executing ProjectManager

`bool GeneratePatch()`: starts generating the patch asynchronously in a separate thread. This function will return *false*, if ProjectManager is already running

### Fetching ProjectManager's progress

There are two ways to fetch ProjectManager's progress: 

- **1. Calling the following methods and properties manually from time to time**
 
`string FetchLog()`: fetches the next log that ProjectManager has generated. Returns *null*, if there is no log in the queue

`void Cancel()`: cancels the operation

`bool IsRunning { get; }`: returns *true* if ProjectManager is currently running

- **2. Using a ProjectManager.IListener object**

You can register a listener to ProjectManager using the `SetListener` function. This listener will receive the following callbacks:

```csharp
void LogReceived( string log );
void Finished(); // ProjectManager finished running
```

Be aware that any expensive operations performed in these callbacks will block the ProjectManager's thread.

### Fetching the result of the operation

`PatchResult Result { get; }`: returns *PatchResult.Success* if patch is created successfully, *PatchResult.Failed* otherwise. Its value should be checked after *IsRunning* returns *false*

**Example code:** [SimplePatchToolConsoleApp.Program.ProjectGeneratePatch](https://github.com/yasirkula/SimplePatchTool/blob/master/Extras/SimplePatchToolConsoleApp/Program.cs)

## [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

![unity-create-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/Images/editor-window.png)

Simply open the **Window-Simple Patch Tool** window, enter the project directory's path and click **Generate Patch**.