You need to fill the `Other\DownloadLinks.txt` file in your project diretory with the download links of your patch files. To do so, you can follow [this tutorial](Providing-Custom-Download-Links). Afterwards, you can update your VersionInfo with these download links as follows:

## [Via the console app](About-the-Console-App)

Use the `Patcher project_update_links` command. It takes the following arguments:

- **projectRoot:** path of the project's directory
- **silent:** (*optional*)(**_flag_**) progress will not be logged to the console

**Example:** `Patcher project_update_links -projectRoot="C:\MyProject"`

## Via Scripting API

**Namespace:** SimplePatchToolCore

```csharp
ProjectManager project = new ProjectManager( projectRoot );
project.UpdateDownloadLinks();
```

## [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

![unity-create-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/Images/editor-window.png)

Simply open the **Window-Simple Patch Tool** window, enter the project directory's path and click **Update Download Links**.