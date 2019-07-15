Some servers may not be suitable for BaseDownloadURL, e.g. Google Drive™ and Dropbox™ use unique ids in their download links. Or, you may want to use custom download urls for some files (rest of the files will be downloaded from BaseDownloadURL). For files that won't be using BaseDownloadURL, you have to provide a *DownloadURL* (for repair patch '.lzdat' files, incremental patch '*PATCH_CODE.patch*' files and installer patch '*Installer.patch*' file) and/or *InfoURL* (for PatchInfo '*PATCH_CODE.info*' files). There are two ways to do so (this tutorial assumes that the patch files are stored in a directory called *PatchFilesServer* on your server):

## A. Manual Method

You basically fetch the download link of each file manually and paste it to VersionInfo by hand. With this method, you must handle the [escaped XML characters](https://stackoverflow.com/a/1091953/2373034) correctly in the download links (e.g. `https://myserver.com/fileUrl&export=download` becomes `https://myserver.com/fileUrl&amp;export=download`).

<details><summary><b>Google Drive™</b></summary><p>

For each patch file, right click the file in Drive, select "*Get shareable link*" and paste the link to VersionInfo.
</p></details>

<details><summary><b>Dropbox™</b></summary><p>

For each patch file:

1. select the file and click *Share*
2. click the *Create a link* button and copy the share link
3. replace the `?dl=0` part at the end of the share link with `?dl=1`
4. paste the updated share link (with `?dl=1`) to VersionInfo
</p></details>

<details><summary><b>Custom Server</b></summary><p>

If BaseDownloadURL is not an option for your server, for each patch file, make sure that the file is public and paste its download url to VersionInfo.
</p></details>

## B. Automated Method

A text file that holds the download links of the patch files in `{File relative path} {File download url}` format (one file per line) is used to automatically update the download links. With this method, the main challenge is to generate the text file holding the download links. Please note that it's optional to enter "*RepairPatch/*", "*IncrementalPatch/*" or "*InstallerPatch/*" to the "*File relative path*".

### B.1. Generating Download Links Holder

First, we'll have to generate a text file holding the download links of the patch files:

<details><summary><b>Google Drive™</b></summary><p>

1. add [Download Link Generator for Drive™](https://github.com/yasirkula/DownloadLinkGeneratorForGoogleDrive) to your Drive
2. right click the *PatchFilesServer* directory on Drive and select **Open with-Download Link Generator**
3. after it says "*Status: finished*", copy the output and paste it inside an empty text file on your computer
</p></details>

<details><summary><b>Dropbox™</b></summary><p>

1. authenticate [Download Link Generator for Dropbox™](https://yasirkula.net/dropbox/downloadlinkgenerator/)
2. enter the path of the *PatchFilesServer* directory to the "*Path to file/folder:*" field (e.g. if *PatchFilesServer* resides at the root of your Dropbox, simply enter *PatchFilesServer/* )
3. enable the "*Automatically share unshared file(s) publicly*" option and click *Go!*
4. after it says "*Status: finished*", copy the output and paste it inside an empty text file on your computer
</p></details>

<details><summary><b>Custom Server</b></summary><p>

You have to write a custom server script to help you generate the download links holder.
</p></details>

### B.2. Updating Download Links

Depending on how you've created your patch, the steps you should follow to update your VersionInfo's download links with the *download links holder* vary slightly:

- [Using ProjectManager (recommended)](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Updating-Download-Links)
- [Using legacy method](https://github.com/yasirkula/SimplePatchTool/wiki/Legacy:-Updating-Download-Links)