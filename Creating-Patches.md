## Prerequisites

- take a look at the [Glossary](Glossary) to familiarize yourself with the terms that are used throughout the wiki
- [integrate SimplePatchTool](Integrating-SimplePatchTool), if you haven't done already
- build/compile the applicationproject
- see the [Recommended Project Structure](Recommended-Project-Structure)

---

There are two ways to create patches:

## A. Using ProjectManager (recommended)

<details><summary><i>Click here to show/hide</i></summary><p>

*If you were using the legacy method to create patches, you can easily [migrate to ProjectManager](Migrating-to-ProjectManager).*

1. [Create a project](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create) (if you haven't already done so)
   - See [About Projects](About-Projects) to learn more about the structure of your project and customize its settings
   - If this is a self patching app, [create a self patcher](Creating-Self-Patcher-Executable) and put its files inside the project's *SelfPatcher* directory
2. [Generate the patch](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Generating-Patch)
3. [Upload the patch files to the server of your choice](Hosting-Patch-Files)
4. [Update the download links in VersionInfo](Updating-Download-Links-in-VersionInfo)
5. During the integration phase, if you've used *UseVersionInfoVerifier*/*UsePatchInfoVerifier* to verify the downloaded patch files using a public RSA key, then [sign your patch file(s)](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Signing-&-Verifying-Patches#signing-patches) with the private RSA key
6. Update the *VersionInfo.info* [at *versionInfoURL*](Generating-versionInfoURL)
</p></details>

## B. Using legacy method

<details><summary><i>Click here to show/hide</i></summary><p>

1. If this is a self patching app, [create a self patcher](Creating-Self-Patcher-Executable) and put its files inside a subdirectory called *SPPatcher* in your application directory (built project)
2. [Generate the patch](https://github.com/yasirkula/SimplePatchTool/wiki/Legacy:-Generating-Patch)
3. If your previous patch had any `<IncrementalPatch>`es in its VersionInfo, copy them to the newest VersionInfo (only if they weren't copied automatically)
4. [Upload the patch files to the server of your choice](Hosting-Patch-Files)
5. [Update the download links in VersionInfo](Updating-Download-Links-in-VersionInfo)
6. During the integration phase, if you've used *UseVersionInfoVerifier*/*UsePatchInfoVerifier* to verify the downloaded patch files using a public RSA key, then [sign your patch file(s)](https://github.com/yasirkula/SimplePatchTool/wiki/Legacy:-Signing-&-Verifying-Patches#signing-patches) with the private RSA key
7. Update the *VersionInfo.info* [at *versionInfoURL*](Generating-versionInfoURL)
</p></details>

After you create a patch, a file named [{PROJECT_NAME}_vers.sptv](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolCore/Utilities/PatchParameters.cs) will automatically be created in the new version's directory. This file stores the version number of the application.