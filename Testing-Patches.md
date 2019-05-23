You can use the `Patcher apply` command to try applying a patch from the [console app](About-the-Console-App):

- **root:** root path of the application that is to be updated
- **versionURL:** url of the VersionInfo
- **dontUseIncrementalPatch:** (*optional*)(**_flag_**) SimplePatchTool will not apply incremental patches
- **dontUseRepairPatch:** (*optional*)(**_flag_**) SimplePatchTool will not apply repair patch
- **dontUseInstallerPatch:** (*optional*)(**_flag_**) SimplePatchTool will not apply installer patch
- **verifyFiles:** (*optional*)(**_flag_**) files on the server [will be verified](Verifying-Files-on-Server)
- **silent:** (*optional*)(**_flag_**) progress will not be logged to console
- **versionInfoKey:** (*optional*) path of the **public** RSA key that will be used to [verify the VersionInfo](Signing-&-Verifying-Patches)
- **patchInfoKey:** (*optional*) path of the **public** RSA key that will be used to [verify PatchInfo's](Signing-&-Verifying-Patches)

Currently, it is not possible to test self patching from the console app.

**Example:** `Patcher apply -root="C:\App v1.1" -versionURL="https://www.myserver.com/PatchFiles/VersionInfo.info"`

To only check for updates via the console app, use the `Patcher check_updates` command. In addition to *root*, *versionURL*, *silent* and *versionInfoKey* arguments mentioned above, it can take the following argument:

- **checkVersionOnly:** (*optional*)(**_flag_**) when enabled, only the version code of the application is compared against the VersionInfo to see if there is an update. Otherwise, hashes and sizes of the files in the application directory are compared against VersionInfo (i.e. integrity check)

**Example:** `Patcher check_updates -root="C:\App v1.1" -versionURL="https://www.myserver.com/PatchFiles/VersionInfo.info"`

### Testing on local file system

After creating a patch, you can quickly test it via the console app without having to upload the files to a server first. To do this, simply assign the *PatchFiles* (or *Output*) directory to *VersionInfo.info*'s *BaseDownloadURL*: `<BaseDownloadURL>file://C:\Users\USERNAME\Desktop\Project\Output\</BaseDownloadURL>` (notice how the path ends with a path separator char)(don't forget to revert its value afterwards). Then, use `file://C:\Users\USERNAME\Desktop\Project\Output\VersionInfo.info` as the *versionURL* while testing the patch via the console app.