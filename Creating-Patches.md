**NOTE:** before creating your first patch, you should [integrate SimplePatchTool to your app](Integrating-SimplePatchTool). You are also recommended to see the [Recommended Project Structure](Recommended-Project-Structure).

There are two ways to create patches:

## A. Using ProjectManager (recommended)

<details><summary><i>Click here to show/hide</i></summary><p>

*If you were using the legacy method to create patches, you can easily [migrate to ProjectManager](Migrating-to-ProjectManager).*

1. [Create a project](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create) (if you haven't already done so)
   - See [About Projects](About-Projects) to learn more about the structure of your project and customize its settings
   - If this is a self patching app, [create a self patcher executable](Creating-Self-Patcher-Executable) and put its files inside the project's *SelfPatcher* directory
2. [Generate the patch](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Generating-Patch)
3. [upload the patch files to the server of your choice](Hosting-Patch-Files)
4. [update the download links in VersionInfo](Updating-Download-Links-in-VersionInfo)
5. update the *VersionInfo.info* [on your server](Generating-versionInfoURL)
</p></details>

## B. Using legacy method

<details><summary><i>Click here to show/hide</i></summary><p>

1. If this is a self patching app, [create a self patcher executable](Creating-Self-Patcher-Executable) and put its files inside a subdirectory called *SPPatcher* in your application directory
2. [Generate the patch](https://github.com/yasirkula/SimplePatchTool/wiki/Legacy:-Generating-Patch)
3. if your previous patch had any `<IncrementalPatch>`es in its VersionInfo, copy them to the newest VersionInfo
4. [upload the patch files to the server of your choice](Hosting-Patch-Files/d95aaef376063777ea5e6911d875e890eb7ce935)
5. [update the download links in VersionInfo](Updating-Download-Links-in-VersionInfo)
6. update the *VersionInfo.info* [on your server](Generating-versionInfoURL)
</p></details>

After you create a patch, a file named [{PROJECT_NAME}_vers.sptv](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolCore/Utilities/PatchParameters.cs) will automatically be created in the new version's directory. This file simply stores the version of the application.