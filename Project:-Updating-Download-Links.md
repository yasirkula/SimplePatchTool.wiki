After filling the `Other\DownloadLinks.txt` file in your project directory with the [download links of your patch files](Providing-Custom-Download-Links#b1-generating-download-links-holder), you can update your VersionInfo with these download links as follows:

## [Via the console app](About-the-Console-App)

<details><summary><i>Click here to show/hide</i></summary><p>

Use the `Patcher project_update_links` command. It takes the following arguments:

- **projectRoot:** path of the project's directory
- **silent:** (*optional*)(**_flag_**) progress will not be logged to the console

**Example:** `Patcher project_update_links -projectRoot="C:\MyProject"`
</p></details>

## Via Scripting API

<details><summary><i>Click here to show/hide</i></summary><p>

**Namespace:** SimplePatchToolCore

```csharp
ProjectManager project = new ProjectManager( projectRoot );
project.UpdateDownloadLinks();
```
</p></details>

## [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

<details><summary><i>Click here to show/hide</i></summary><p>

![unity-create-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/Images/editor-window.png)

Simply open the **Window-Simple Patch Tool** window, enter the project directory's path and click **Update Download Links**.
</p></details>