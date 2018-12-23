In this tutorial, you will see how to add self patching support to a simple console app. This process can easily be applied to a GUI-based app, as well.

**Video tutorial:** https://www.youtube.com/watch?v=YUwgsfYQKFo

- create a console app project and add **SimplePatchToolCore.dll** as reference to it
- change *Program.cs* as following:

```csharp
using SimplePatchToolCore;
using System;
using System.IO;
using System.Threading;

namespace SPTSelfPatchingAppDemo
{
	class Program
	{
		private const int VERSION = 1;
		private const string VERSION_INFO_URL = "SEE: https://github.com/yasirkula/SimplePatchTool/wiki/Generating-versionInfoURL";

		private static readonly string SELF_PATCHER_PATH = string.Concat( "SPPatcher", Path.DirectorySeparatorChar, "SelfPatcher.exe" );

		static void Main( string[] args )
		{
			Console.WriteLine( "VERSION: " + VERSION );
			Console.WriteLine( "Checking for updates..." );

			SimplePatchTool patcher = new SimplePatchTool( Path.GetDirectoryName( PatchUtils.GetCurrentExecutablePath() ), VERSION_INFO_URL );
			patcher.UseRepairPatch( true ).UseIncrementalPatch( true ).LogProgress( true );

			if( !patcher.CheckForUpdates( false ) ) // false: each file is checked one-by-one to see if the app is up-to-date
				Console.WriteLine( "Looks like SimplePatchTool is busy (SimplePatchTool.IsRunning)" );
			else
			{
				WaitForPatcher( patcher );

				if( patcher.Result == PatchResult.AlreadyUpToDate )
					Console.WriteLine( "App is already up-to-date!" );
				else if( patcher.Result == PatchResult.Failed )
					Console.WriteLine( "Operation failed..." );
				else
				{
					Console.WriteLine( "An update is available! Proceed? (y/n)" );
					if( Console.ReadLine().ToLowerInvariant() == "y" )
					{
						if( !patcher.Run( true ) ) // true: self patching
							Console.WriteLine( "Looks like SimplePatchTool is busy (SimplePatchTool.IsRunning)" );
						else
						{
							WaitForPatcher( patcher );

							if( patcher.Result == PatchResult.AlreadyUpToDate )
								Console.WriteLine( "App is already up-to-date!" );
							else if( patcher.Result == PatchResult.Failed )
								Console.WriteLine( "Operation failed..." );
							else
							{
								Console.WriteLine( "App will restart itself to finalize the update. Hit Enter to proceed..." );
								Console.ReadLine();

								if( !patcher.ApplySelfPatch( SELF_PATCHER_PATH, PatchUtils.GetCurrentExecutablePath() ) )
								{
									FetchLogs( patcher );
									Console.WriteLine( "Something went wrong" );
								}
							}
						}
					}
				}
			}

			Console.ReadLine();
		}

		private static void WaitForPatcher( SimplePatchTool patcher )
		{
			while( patcher.IsRunning )
			{
				FetchLogs( patcher );
				Thread.Sleep( 300 );
			}

			FetchLogs( patcher );
		}

		private static void FetchLogs( SimplePatchTool patcher )
		{
			IOperationProgress progress = patcher.FetchProgress();
			while( progress != null )
			{
				Console.WriteLine( string.Concat( progress.Percentage, "% ", progress.ProgressInfo ) );
				progress = patcher.FetchProgress();
			}

			string log = patcher.FetchLog();
			while( log != null )
			{
				Console.WriteLine( log );
				log = patcher.FetchLog();
			}
		}
	}
}
```

- follow [these steps](https://github.com/yasirkula/SimplePatchTool/wiki/Generating-versionInfoURL) and paste VersionInfo's url to the **VERSION_INFO_URL** constant
- decide on where you'd like to put the self patcher executable at and fill **SELF_PATCHER_PATH** accordingly. The default and [the recommended way](Recommended-Project-Structure) is to put it inside a subdirectory called *SPPatcher*
- build the project and move the generated executables and libraries to an empty directory (let's say *Build1*)
- [create a self patcher executable](Creating-Self-Patcher-Executable) and put it inside an empty subdirectory called *SPPatcher* inside *Build1* (if you changed the value of *SELF_PATCHER_PATH*, then rename the subdirectory accordingly)
- [create a patch using the *Build1* directory as **-root** path](https://github.com/yasirkula/SimplePatchTool/wiki/Creating-Patches#1-creating-a-patch)
- don't forget to complete the [After Creating a New Patch](https://github.com/yasirkula/SimplePatchTool/wiki/Creating-Patches#2-after-creating-a-new-patch) part
- now, increment the value of **VERSION**, rebuild the project and move the files to another empty directory (let's say *Build2*)
- copy&paste the *SPPatcher* subdirectory from *Build1* to *Build2*
- [create a patch using *Build2* as **-root** path and *Build1* as **-prevRoot** path while also increasing the value of **-version**](https://github.com/yasirkula/SimplePatchTool/wiki/Creating-Patches#1-creating-a-patch)
- if you get an error message like `ERROR: directory ... is not empty` while creating the patch, make sure to point the **-out** path to an empty directory
- if you now launch the executable inside *Build1*, you'll see that it'll detect the update and prompt you to update itself to the latest version