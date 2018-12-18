With SimplePatchTool, you can host your patch files virtually anywhere you want as long as clients can access to those files. This tutorial assumes that the patch files (*RepairPatch* and *IncrementalPatch* directories and *VersionInfo.info*) are stored in a directory called *PatchFiles* on your computer.

## A. Google Drive™

**A.1. If this is your first patch**

1. create an empty directory on your Drive (let's say *PatchFilesServer*)
2. right click the *PatchFilesServer* directory and select "*Get shareable link*" to make this directory public
3. drag&drop the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory

**A.2. Otherwise**

1. delete the *PatchFilesServer/RepairPatch* directory (if exists)
2. drag&drop the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory
3. drag&drop the contents of the *PatchFiles/IncrementalPatch* directory (if exists) into the *PatchFilesServer/IncrementalPatch* directory. If *PatchFilesServer/IncrementalPatch* directory does not exist, create it manually

## B. Dropbox™

**B.1. If this is your first patch**

1. create an empty directory on your Dropbox (let's say *PatchFilesServer*)
2. drag&drop the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory

**B.2. Otherwise**

1. delete the *PatchFilesServer/RepairPatch* directory (if exists)
2. drag&drop the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory
3. drag&drop the contents of the *PatchFiles/IncrementalPatch* directory (if exists) into the *PatchFilesServer/IncrementalPatch* directory. If *PatchFilesServer/IncrementalPatch* directory does not exist, create it manually

## C. Custom Server

**C.1. If this is your first patch**

1. create an empty directory on your server (let's say *PatchFilesServer*)
2. upload the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory
3. make sure that *PatchFilesServer* and its contents (recursive) are public

**C.2. Otherwise**

1. delete the *PatchFilesServer/RepairPatch* directory (if exists)
2. upload the *PatchFiles/RepairPatch* directory (if exists) into the *PatchFilesServer* directory
3. upload the contents of the *PatchFiles/IncrementalPatch* directory (if exists) into the *PatchFilesServer/IncrementalPatch* directory. If *PatchFilesServer/IncrementalPatch* directory does not exist, create it manually
4. make sure that *PatchFilesServer* and its contents (recursive) are public

### Example Directory Structure

After following this tutorial, patch files on your server should be organized similar to this:

**Initial version**

```
PatchFilesServer/
└── RepairPatch/
    └── ...Repair patch files...
```

**Second version**

```
PatchFilesServer/
├── RepairPatch/
│   └── ...Repair patch files...
└── IncrementalPatch/
    ├── 1_0__1_1.info // patches from 1.0 to 1.1
    └── 1_0__1_1.patch
```

**Third version**

```
PatchFilesServer/
├── RepairPatch/
│   └── ...Repair patch files...
└── IncrementalPatch/
    ├── 1_0__1_1.info // patches from 1.0 to 1.1
    ├── 1_0__1_1.patch
    ├── 1_1__1_2.info // patches from 1.1 to 1.2
    └── 1_1__1_2.patch
```

For launchers, you may have two separate *PatchFilesServer* directories: one for the launcher's patch(es) and one for the main app's patch(es).