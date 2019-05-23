**NOTE:** before creating your first patch, you should [integrate SimplePatchTool to your app](Integrating-SimplePatchTool). You are also recommended to see the [Recommended Project Structure](Recommended-Project-Structure).

There are two ways to create patches:

- **Using ProjectManager (recommended)**
  1. [Create a project](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create) (if you haven't already done so)
  2. [Generate the patch](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Generating-Patch)
  3. [upload the patch files to the server of your choice](Hosting-Patch-Files)
  4. [update the download links in VersionInfo](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Updating-Download-Links)
  5. update the *VersionInfo.info* [on your server](Generating-versionInfoURL)
- **Using PatchCreator (legacy)**
  1. [Generate the patch](https://github.com/yasirkula/SimplePatchTool/wiki/PatchCreator:-Generating-Patch)
  2. if your previous patch had any `<IncrementalPatch>`es in its VersionInfo, copy them to the newest VersionInfo
  3. [upload the patch files to the server of your choice](Hosting-Patch-Files/d95aaef376063777ea5e6911d875e890eb7ce935)
  4. [update the download links in VersionInfo](Updating-Download-Links-in-VersionInfo)
  5. update the *VersionInfo.info* [on your server](Generating-versionInfoURL)

After you create a patch, a file named [{PROJECT_NAME}_vers.sptv](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolCore/Utilities/PatchParameters.cs) will automatically be created in the new version's directory. This file simply stores the version of the application.