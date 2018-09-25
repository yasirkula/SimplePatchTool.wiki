With SimplePatchTool, you can host your patch files virtually anywhere you want as long as clients can access to those files. This tutorial assumes that the patch files (*RepairPatch* and *IncrementalPatch* directories and *VersionInfo.info*) are stored in a directory called *PatchFiles* on your computer.

## A. Google Drive™

**A.1. If this is your first patch**

1. create an empty directory on your Drive (let's say *PatchFilesServer*)
2. right click the *PatchFilesServer* directory and select "*Get shareable link*" to make this directory public
3. drag&drop the *PatchFiles/RepairPatch* and *PatchFiles/IncrementalPatch* directories (if exist) into the *PatchFilesServer* directory

**A.2. Otherwise**

1. delete the *PatchFilesServer/RepairPatch* directory (if exists)
2. drag&drop the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory
3. drag&drop the contents of the *PatchFiles/IncrementalPatch* directory (if exists) into the *PatchFilesServer/IncrementalPatch* directory. If *PatchFilesServer/IncrementalPatch* directory does not exist, create it manually

## B. Dropbox™

**B.1. If this is your first patch**

1. create an empty directory on your Dropbox (let's say *PatchFilesServer*)
2. drag&drop the *PatchFiles/RepairPatch* and *PatchFiles/IncrementalPatch* directories (if exist) into the *PatchFilesServer* directory

**B.2. Otherwise**

1. delete the *PatchFilesServer/RepairPatch* directory (if exists)
2. drag&drop the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory
3. drag&drop the contents of the *PatchFiles/IncrementalPatch* directory (if exists) into the *PatchFilesServer/IncrementalPatch* directory. If *PatchFilesServer/IncrementalPatch* directory does not exist, create it manually

## C. Custom Server

**C.1. If this is your first patch**

1. create an empty directory on your server (let's say *PatchFilesServer*)
2. upload the *PatchFiles/RepairPatch* and *PatchFiles/IncrementalPatch* directories (if exist) into the *PatchFilesServer* directory
3. make sure that *PatchFilesServer* and its contents (recursive) are public

**C.2. Otherwise**

1. delete the *PatchFilesServer/RepairPatch* directory (if exists)
2. upload the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory
3. upload the contents of the *PatchFiles/IncrementalPatch* directory (if exists) into the *PatchFilesServer/IncrementalPatch* directory. If *PatchFilesServer/IncrementalPatch* directory does not exist, create it manually
4. make sure that *PatchFilesServer* and its contents (recursive) are public

## D. Testing on Local File System

After creating a patch, you can test it via the [console app](Applying-Patches#via-the-console-app) without having to upload the files to a server first. To do this, simply assign the *PatchFiles* directory to *VersionInfo.info*'s *BaseDownloadURL*: `<BaseDownloadURL>file://C:\Users\USERNAME\Desktop\PatchFiles\</BaseDownloadURL>` (notice how the path ends with a path separator char). Then, use `file://C:\Users\USERNAME\Desktop\PatchFiles\VersionInfo.info` as the *versionURL* while applying the patch via the console app.