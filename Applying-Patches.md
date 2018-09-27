### [Via the console app](About-the-Console-App)

Use the `Patcher apply` command:

- **root:** root path of the application that is to be updated
- **versionURL:** url of the VersionInfo
- **dontUseIncrementalPatch:** (*optional*)(**_flag_**) SimplePatchTool will not apply incremental patches
- **dontUseRepairPatch:** (*optional*)(**_flag_**) SimplePatchTool will not apply repair patch
- **verifyFiles:** (*optional*)(**_flag_**) files on the server [will be verified](Verifying-Files-on-Server)
- **silent:** (*optional*)(**_flag_**) progress will not be logged to console
- **versionInfoKey:** (*optional*) path of the **public** RSA key that will be used to [verify the VersionInfo](Signing-&-Verifying-Patches#via-scripting-api-1)
- **patchInfoKey:** (*optional*) path of the **public** RSA key that will be used to [verify PatchInfo's](Signing-&-Verifying-Patches#via-scripting-api-1)

Currently, it is not possible to test self patching from the console app.

**Example:** `Patcher apply -root="C:\App v1.1" -versionURL="https://www.myserver.com/PatchFiles/VersionInfo.info"`

To check for updates only, use the `Patcher check_updates` command. In addition to *root*, *versionURL*, *silent* and *versionInfoKey* arguments mentioned above, it can take the following argument:

- **checkVersionOnly:** (*optional*)(**_flag_**) when enabled, version number of the application is compared against the VersionInfo to see if there is an update. Otherwise, hashes and sizes of the files in the application directory are compared against VersionInfo (i.e. integrity check)

**Example:** `Patcher check_updates -root="C:\App v1.1" -versionURL="https://www.myserver.com/PatchFiles/VersionInfo.info"`

### Via Scripting API

**Namespace:** SimplePatchToolCore

`public SimplePatchTool( string rootPath, string versionInfoURL )`: creates a new SimplePatchTool instance. Its parameters correspond to the *root* and *versionURL* arguments mentioned in the [console app section](#via-the-console-app)

`SimplePatchTool UseRepairPatch( bool canRepairPatch )`: sets whether or not repair patch can be used to patch the application

`SimplePatchTool UseIncrementalPatch( bool canIncrementalPatch )`: sets whether or not incremental patches can be used to patch the application

`SimplePatchTool VerifyFilesOnServer( bool verifyFiles )`: if *verifyFiles* is set to *true*, files on the server [will be verified](Verifying-Files-on-Server)

`SimplePatchTool UseCustomDownloadHandler( DownloadHandlerFactory factoryFunction )`: instructs SimplePatchTool to use a custom download handler. By default, [a WebClient based download handler is used](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolCore/Other/PatchDownloadManager.cs) but on some platforms (e.g. Unity), WebClient may not support *https* urls. In such cases, you may want to use a custom download handler implementation that supports *https*. **DownloadHandlerFactory** has the following signature: `delegate IDownloadHandler DownloadHandlerFactory()`

`SimplePatchTool UseCustomFreeSpaceCalculator( FreeDiskSpaceCalculator freeSpaceCalculatorFunction )`: by default, SimplePatchTool uses the *DriveInfo.AvailableFreeSpace* property to determine the free space of a drive but on some platforms (e.g. Unity), it may not be supported. In such cases, you may want to use a custom function to calculate the free space of a drive correctly (or, you can use a function that returns *long.MaxValue* to skip free space check entirely). **FreeDiskSpaceCalculator** has the following signature: `delegate long FreeDiskSpaceCalculator( string drive )`

`SimplePatchTool UseVersionInfoVerifier( XMLVerifier verifierFunction )`: instructs SimplePatchTool to verify the downloaded VersionInfo with the provided function. **XMLVerifier** has the following signature: `delegate bool XMLVerifier( ref string xmlContents )`. This function must return *true* only if the downloaded VersionInfo (**xmlContents**) is genuine. If you use a custom layer of security that e.g. encrypts the contents of the VersionInfo, you should first decrypt *xmlContents*

`SimplePatchTool UsePatchInfoVerifier( XMLVerifier verifierFunction )`: instructs SimplePatchTool to verify the downloaded PatchInfo's with the provided function. For example, the following code uses the *XMLSigner.VerifyXMLContents* function to verify the VersionInfo and PatchInfo files that have been signed with the [XMLSigner.SignXMLFile](Signing-&-Verifying-Patches#via-scripting-api) function (or with the `Patcher sign_xml` console command):

```csharp
patcher.UseVersionInfoVerifier( ( ref string xml ) => XMLSigner.VerifyXMLContents( xml, publicRSAKey ) )
       .UsePatchInfoVerifier( ( ref string xml ) => XMLSigner.VerifyXMLContents( xml, publicRSAKey ) );
```

`SimplePatchTool LogProgress( bool value )`: sets whether or not SimplePatchTool should log any **IOperationProgress** data. This interface has two properties: `int Percentage { get; }` (between 0 and 100) and `string ProgressInfo { get; }` (localized description for the progress). Currently, two operations provide progress info: **DownloadProgress** and **FilePatchProgress**

`SimplePatchTool SilentMode( bool silent )`: sets whether or not SimplePatchTool should log anything (excluding **IOperationProgress** data)

`SimplePatchTool LogToFile( bool value )`: sets whether or not SimplePatchTool should write logs to a file. This log file will be located inside the cache directory with name *logs.dat*. Note that this file gets deleted when the cache directory is cleared after a successful patch

`bool CheckForUpdates( bool checkVersionOnly = true )`: checks whether or not app is up-to-date asynchronously in a separate thread. Returns *false*, if SimplePatchTool is already checking for updates or applying a patch. If **checkVersionOnly** is set to *true*, only the version number of the app (the file with *sptv* extension) is compared against the VersionInfo's version number. Otherwise, hashes and sizes of the files in the application directory are compared against VersionInfo (i.e. integrity check)

`bool Run( bool selfPatching )`: starts patching the application directory (*rootPath*) asynchronously in a separate thread. It is not mandatory to check for updates beforehand because this function internally checks for updates, as well. You should perform self patching only if you have a self patcher executable that was distributed with your application. This function returns *false*, if SimplePatchTool is already running

`string FetchLog()`: fetches the next log that SimplePatchTool has generated. Returns *null*, if there is no log in the queue

`IOperationProgress FetchProgress()`: returns an *IOperationProgress* instance if patcher's progress has changed, *null* otherwise

`void Cancel()`: cancels the current operation

`bool IsRunning { get; }`: returns true if SimplePatchTool is currently checking for updates or applying a patch

`PatchOperation Operation { get; }`: returns **CheckingForUpdates**, if last operation was/currently running is *CheckForUpdates*; **Patching**, if it was *Run(false)* and **SelfPatching**, if it was *Run(true)*

`PatchResult Result { get; }`: returns different values for different *Operation*'s. Its value should be checked after *IsRunning* returns *false*:

- **CheckingForUpdates**: returns *PatchResult.AlreadyUpToDate* if app is up-to-date, *PatchResult.Success* if there is an update for the app, and *PatchResult.Failed* if there was an error while checking for updates
- **Patching**/**SelfPatching**: returns *PatchResult.AlreadyUpToDate* if app is already up-to-date, *PatchResult.Success* if app is updated successfully, and *PatchResult.Failed* if there was an error while updating the app. In self patching mode, a value of *PatchResult.Success* means that we are ready to terminate the app and launch the self patcher executable (see *ApplySelfPatch* function below) 

`PatchStage PatchStage { get; }`: returns the current stage of the patcher (e.g. *CheckingUpdates*, *DownloadingFiles*, *DeletingObsoleteFiles* and so on)

`PatchFailReason FailReason { get; }`: if *Result* is *PatchResult.Failed*, this property stores why the patcher has failed (e.g. *Cancelled*, *InsufficientSpace*, *XmlDeserializeError* and so on). You may want to execute special logic for the following cases:

- **RequiresAdminPriviledges**: we need admin permissions to update the files in the application directory
- **FilesAreNotUpToDateAfterPatch**: after applying the patch, app is somehow still not up-to-date
- **UnderMaintenance_AbortApp**: servers are currently under maintenance and users should not be allowed to launch the app
- **UnderMaintenance_CanLaunchApp**: servers are currently under maintenance but users can continue using the app

`string FailDetails { get; }`: if *Result* is *PatchResult.Failed*, returns a localized string that briefly explains why the patcher has failed

`bool ApplySelfPatch( string selfPatcherExecutable, string postSelfPatchExecutable = null )`: terminates the app and runs the self patcher. You must pass the path of the self patcher executable to the **selfPatcherExecutable** parameter. If you'd like to launch an executable after self patcher executes successfully (e.g. to restart the app after self patching is complete), pass the path of that executable to the **postSelfPatchExecutable** parameter. This function should only be called if *Operation* is *SelfPatching* and *Result* is *Success*. Returns *false*, if something goes wrong

**Example code:** [SimplePatchToolConsoleApp.Program.CheckForUpdates](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolConsoleApp/Program.cs) and [SimplePatchToolConsoleApp.Program.ApplyPatch](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolConsoleApp/Program.cs)

**NOTE:** it is possible for an application to self patch itself, which eliminates the need for a launcher; but it is not recommended for large applications because if user terminates the self patcher before it updates all the files in the application directory (which may take some time for large applications), then the application may become corrupt.