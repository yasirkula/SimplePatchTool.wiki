### A. Using a Pre-existing Self Patcher Executable

#### A.1. SelfPatcherWinForms

![self-patcher-winforms](https://raw.githubusercontent.com/yasirkula/SimplePatchTool/master/Images/selfpatcher-winforms.png)

This project is WinForms-based and thus, it might require Mono to compile this project on OSX and Linux platforms. To create the self patcher executable, follow these steps:

1. open [SimplePatchToolExtras.sln](https://github.com/yasirkula/SimplePatchTool/tree/master/Extras#selfpatcherwinforms)
2. rebuild the **SelfPatcherWinForms** project
3. inside the *SelfPatcherWinForms\bin\Release* directory, copy the **SelfPatcher.exe** and **SelfPatcherCore.dll** files and paste them to your self patcher directory

#### A.2. SelfPatcherConsoleApp

This project is console-based and therefore can be compiled in Visual Studio without any issues on all platforms. To create the self patcher executable, follow these steps:

1. open [SimplePatchToolExtras.sln](https://github.com/yasirkula/SimplePatchTool/tree/master/Extras#selfpatcherconsoleapp)
2. rebuild the **SelfPatcherConsoleApp** project
3. inside the *SelfPatcherConsoleApp\bin\Release* directory, copy the **SelfPatcher.exe** and **SelfPatcherCore.dll** files and paste them to your self patcher directory

### B. Creating Your Own Self Patcher Executable

To create your own self patcher, you should first add a reference to the *SelfPatcherCore* module (or, if you don't want to ship your self patcher executable with a *SelfPatcherCore.dll* file, copy&paste the contents of the SelfPatcherCore module into your project). You can examine [SelfPatcherConsoleApp.Program](https://github.com/yasirkula/SimplePatchTool/blob/master/Extras/SelfPatcherConsoleApp/Program.cs) and/or [SelfPatcherWinForms.SelfPatcherWindow](https://github.com/yasirkula/SimplePatchTool/blob/master/Extras/SelfPatcherWinForms/SelfPatcherWindow.cs) to see how they use the SelfPatcherCore module to self patch an app.

Basically, you use a [SelfPatcherCore.SelfPatcher](https://github.com/yasirkula/SimplePatchTool/blob/master/SelfPatcherCore/SelfPatcher.cs) object to self patch the app. SelfPatcher communicates with your app via a [SelfPatcherCore.ISelfPatcherListener](https://github.com/yasirkula/SimplePatchTool/blob/master/SelfPatcherCore/ISelfPatcherListener.cs) object. When the app is self patched successfully, the **ISelfPatcherListener.OnSuccess** function is called. After this function is invoked, you should call the **SelfPatcher.ExecutePostSelfPatcher** function to finalize the self patching process. Please note that calling this function will also terminate the self patcher executable.

## Security Notice

If possible, sign your self patcher executable with a certificate from a trusted CA to avoid common security/antivirus issues on clients' devices.