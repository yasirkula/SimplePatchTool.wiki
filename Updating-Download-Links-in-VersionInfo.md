With SimplePatchTool, you have two options for download links inside *VersionInfo.info*:

## A. Using BaseDownloadURL

If you provide a `<BaseDownloadURL>` (e.g. `<BaseDownloadURL>http://myserver.com/dl?</BaseDownloadURL>`), SimplePatchTool will automatically construct download urls by appending the downloaded file's relative path to the BaseDownloadURL as following:

- repair patch files: e.g. *MyDir/file.bin* will be downloaded from `http://myserver.com/dl?RepairPatch/MyDir/file.bin.lzdat`
- incremental patch files: e.g. *1_0__1_1.patch* will be downloaded from `http://myserver.com/dl?IncrementalPatch/1_0__1_1.patch` and *1_0__1_1.info* will be downloaded from `http://myserver.com/dl?IncrementalPatch/1_0__1_1.info`
- installer patch will be downloaded from `http://myserver.com/dl?InstallerPatch/Installer.patch`

**NOTE:** names of the *RepairPatch*, *IncrementalPatch* and *InstallerPatch* directories are defined inside the [PatchParameters](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolCore/Utilities/PatchParameters.cs) class.

## B. Providing Custom Download Links

Some servers may not be suitable for BaseDownloadURL, e.g. Google Drive™ and Dropbox™ use unique ids in their download links. Or, you may want to use custom download urls for only some of the files and the rest will be downloaded from BaseDownloadURL. For files that won't be using BaseDownloadURL, you have to provide a *DownloadURL*: [Providing Custom Download Links](Providing-Custom-Download-Links)