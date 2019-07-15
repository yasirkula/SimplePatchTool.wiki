**NOTE:** before creating a project, you are recommended to take a look at the [About Projects](About-Projects) section.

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