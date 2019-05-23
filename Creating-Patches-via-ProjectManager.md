A project is basically a directory that contains the following files and folders:

`Settings.xml`: an XML file that is used to configure the patch creation process. There are settings for e.g. whether or not to create a repair patch, how to compress installer patches, ignored paths, BaseDownloadURL and etc.

`Versions`: you need to put each version of your in a subdirectory of this directory. Subdirectory's name should be the same as the version's number. For example, if you have created the 1.0 version of your app, you should put its files inside `Versions\\1.0\\`. You don't need to delete a previous version's subdirectory, even after its patch is created

`Output`: generated patch files will be stored in this directory

`SelfPatcher`: if this is a self patching app, you should put the [self patcher executable](Creating-Self-Patcher-Executable) inside this directory. It will automatically be copied to each new version of your app

`Other`: holds other utility files/folders. For example, it holds a *DownloadLinks.txt* file that can be used to quickly update the download links in the generated VersionInfo. If the project is created via the console app or the Unity plugin, there will also be an RSA key pair (*public.key* and *private.key*) that can be used to sign the generated VersionInfo and/or PatchInfo'es

### Contents

- [Creating a project](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create)
- [Generating a patch](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Generating-Patch)
- [Updating download links with *DownloadLinks.txt*](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Updating-Download-Links)
- [Signing & Verifying patches with *public.key* and *private.key*](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Signing-&-Verifying-Patches)