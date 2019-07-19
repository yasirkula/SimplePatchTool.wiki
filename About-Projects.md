A project is basically a directory that is structured like this:

```
Project directory/
├── Versions/
│   ├── 1.0/
│   │   └── ...Version 1.0 of your app...
│   ├── 1.1/
│   │   └── ...Version 1.1 of your app...
│   └── ...etc...
├── Output/
│   └── ...Its contents are auto-generated...
├── SelfPatcher/
│   └── ...Self patcher executable's files...
├── Other/
│   ├── DownloadLinks.txt
│   ├── public.key (optional)
│   └── private.key (optional)
└── Settings.xml
```

`Versions`: contents of this directory will be used to generate the patch files. You need to put each version of your app in a subdirectory of this folder. Subdirectory's name should be the same as the version's number. For example, if you have created the 1.0 version of your app, you should put its files inside `Versions\1.0\`. You don't need to delete a previous version's subdirectory after creating its patch

`Output`: generated patch files will be stored in this directory

`SelfPatcher`: **(IMPORTANT)** if this is a self patching app, you need to put your self patcher executable inside this directory. It will then automatically be copied to each new version of your app. If you don't have a self patcher executable yet, [you should create one](Creating-Self-Patcher-Executable) now. To get the path of the self patcher executable in your app, call the [PatchUtils.GetDefaultSelfPatcherExecutablePath](Scripting-API-Utilities) function

`Other`: holds other utility files/folders. For example, it holds a *DownloadLinks.txt* file that can be used to quickly update the download links in the generated VersionInfo. If the project is created via the console app or the Unity plugin, there will also be an RSA key pair (*public.key* and *private.key*) that can be used to sign the generated VersionInfo and/or PatchInfo'es

`Settings.xml`: an XML file that is used to configure the patch creation process. It has the following properties:

- **CreateRepairPatch:** sets whether or not a repair patch should be generated while creating a patch
- **CreateInstallerPatch:** sets whether or not an installer patch should be generated while creating a patch
- **CreateIncrementalPatch:** sets whether or not an incremental patch should be generated while creating a patch. If there are only one versions in the *Versions* directory, then no incremental patch will be generated regardless of this setting
- **CreateIncrementalPatchesFromEachPreviousVersionToNewVersion:** assume there are 3 versions in the *Versions* directory: `0.8`, `0.9` and `1.0`. If this value is set to *true*, then incremental patches for both `0.8->1.0` and `0.9->1.0` will be generated. Otherwise, only the `0.9->1.0` incremental patch will be generated. Please note that if *CreateIncrementalPatch* is set to *false*, then no incremental patches will be generated regardless of this setting
- **DontCreatePatchFilesForUnchangedFiles:** if set to *true*, patch files won't be generated for files that didn't change since the last version. This could reduce bandwidth usage while uploading the generated patch files to the server
- **BinaryDiffQuality:** as this value increases, produced incremental patches will be smaller but it will take more time to calculate the binary diff files. Note that increasing this value will have no effect after some point (usually, higher values than the default value will produce the same binary diff file)
- **CompressionFormatRepairPatch:** the compression algorithm used to compress the repair patch files (*LZMA*, *GZIP* or *NONE*)
- **CompressionFormatInstallerPatch:** the compression algorithm used to compress the installer patch files (*LZMA*, *GZIP* or *NONE*)
- **CompressionFormatIncrementalPatch:** the compression algorithm used to compress the incremental patch files (*LZMA*, *GZIP* or *NONE*)
- **BaseDownloadURL:** automatically sets the `<BaseDownloadURL>` of the generated VersionInfo while creating a patch. For more information, please see [Updating Download Links in VersionInfo](Updating-Download-Links-in-VersionInfo#a-using-basedownloadurl)
- **MaintenanceCheckURL:** automatically sets the `<MaintenanceCheckURL>` of the generated VersionInfo while creating a patch. For more information, please see [Checking For Maintenance](Checking-For-Maintenance)
- **IgnoredPaths:** the paths that [SimplePatchTool will ignore](Ignoring-Paths-in-Patches)
- **IsSelfPatchingApp:** if set to *true*, contents of the project's *SelfPatcher* directory will automatically be copied to the latest version's subdirectory before generating the patch. So, if your app is a self patching app, you can copy the self patcher executable with any of its dependencies inside the *SelfPatcher* directory and it will automatically be copied to your versions. Then, at runtime, you can fetch the path of that self patcher executable via `PatchUtils.GetDefaultSelfPatcherExecutablePath("SelfPatcher.exe")`. If the *SelfPatcher* directory is empty, then this setting will have no effect
- **Name:** a unique name for your SimplePatchTool project. This name is used in several key locations, so give it a meaningful name with low collision chance and try not to change it after releasing the first version of your app. Name can contain only English letters and numbers