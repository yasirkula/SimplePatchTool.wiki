There are two ways to create custom download links; this tutorial assumes that the patch files are stored in a directory called *PatchFilesServer* on your server:

## A. Manual Method

You basically fetch the download link of each file manually and paste it to VersionInfo by hand. With this method, you must handle the [escaped XML characters](https://stackoverflow.com/a/1091953/2373034) correctly (e.g. `https://myserver.com/fileUrl&export=download` becomes `https://myserver.com/fileUrl&amp;export=download`).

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

If BaseDownloadURL is not an option for your server, then for each patch file, make sure that the file is public and paste its download url to VersionInfo.
</p></details>

## B. Automated Method

Basically, we fill a text file with the download links in the following format: `{File relative path} {File download url}` (one file per line)("*File relative path*" needn't start with "*RepairPatch/*", "*IncrementalPatch/*" or "*InstallerPatch/*"). Then, this text file is used to update the download links in VersionInfo automatically.

First, create an empty text file called *DownloadLinks.txt*. Then, we'll fill it with download links as follows:

<details><summary><b>Google Drive™</b></summary><p>

1. add [Download Link Generator for Drive™](https://gsuite.google.com/marketplace/app/download_link_generator_for_drive/631283629814) to your Drive ([it is open source!](https://github.com/yasirkula/DownloadLinkGeneratorForGoogleDrive))
2. right click the *PatchFilesServer* directory on Drive and select **Open with-Download Link Generator**
3. after it says "*Status: finished*", copy the output and paste it inside *DownloadLinks.txt*
</p></details>

<details><summary><b>Dropbox™</b></summary><p>

1. authenticate [Download Link Generator for Dropbox™](https://yasirkula.net/dropbox/downloadlinkgenerator/)
2. enter the path of the *PatchFilesServer* directory to the "*Path to file/folder:*" field (e.g. if *PatchFilesServer* resides at the root of your Dropbox, simply enter *PatchFilesServer/* )
3. enable the "*Automatically share unshared file(s) publicly*" option and click *Go!*
4. after it says "*Status: finished*", copy the output and paste it inside *DownloadLinks.txt*
</p></details>

<details><summary><b>Custom Server</b></summary><p>

You have to write a custom server script to help you fill *DownloadLinks.txt* with the download links in the specified format.
</p></details>

After filling *DownloadLinks.txt*, it is time to update the download links inside VersionInfo:

- [Using ProjectManager (recommended)](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Updating-Download-Links)
- [Using legacy method](https://github.com/yasirkula/SimplePatchTool/wiki/Legacy:-Updating-Download-Links)