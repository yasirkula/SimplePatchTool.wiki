With SimplePatchTool, you can host your patch files virtually anywhere you want, as long as clients have access to those files. This tutorial assumes that the patch files (*VersionInfo.info*, any incremental patches and the *RepairFiles* directory) are stored in a directory called *PatchFiles* on your computer.

## A. Google Drive™

1. simply drag&drop the *PatchFiles* directory from your computer to your Drive to upload it as a directory
2. right click the *PatchFiles* directory on Drive and select "*Get shareable link*" to make the contents of this directory public without having to share everything inside it manually

## B. Dropbox™

Drag&drop the *PatchFiles* directory from your computer to your Dropbox to upload it as a directory.

## C. Custom Server

1. upload *PatchFiles* directory to your server
2. make sure that the directory and its contents are public

## D. Testing on Local File System

After creating a patch, you can test it via the [console app](Applying-Patches#via-the-console-app) without having to upload the files to a server first. Simply move the incremental patch files (if any) into the *RepairFiles* subdirectory and assign that directory's path to *VersionInfo.info*'s *BaseDownloadURL*: `<BaseDownloadURL>file://C:\Users\USERNAME\Desktop\PatchFiles\RepairFiles\</BaseDownloadURL>`. Then, use `file://C:\Users\USERNAME\Desktop\PatchFiles\VersionInfo.info` as the *versionURL* while applying the patch via the console app.