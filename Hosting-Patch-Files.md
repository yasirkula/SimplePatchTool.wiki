With SimplePatchTool, you can host your patch files virtually anywhere you want, as long as clients have access to those files. This tutorial assumes that patch files (*VersionInfo.info*, any incremental patches and the *RepairFiles* directory) are stored in a directory called *PatchFiles* on your computer.

## A. Google Drive™

1. simply drag&drop the *PatchFiles* directory from your computer to your Drive to upload it as a directory
2. right click the *PatchFiles* directory on Drive and select "*Get shareable link*" to make the contents of this directory public without having to share everything inside it manually

## B. Dropbox™

Drag&drop the *PatchFiles* directory from your computer to your Dropbox to upload it as a directory.

## C. Custom Server

1. upload *PatchFiles* directory to your server
2. make sure that the directory and its contents are public

## D. Local File System *(For Testing Purposes)*

With this method, you can quickly test your patches without having to upload the files to a server. However, this method requires your app to use different *versionInfoURL*'s in testing mode and in production mode because if you use a single *VersionInfo*, the moment you start using `file://` urls in it, download links will stop working for your clients. So, if you use a hardcoded *versionInfoURL*, you are advised not to use this method.