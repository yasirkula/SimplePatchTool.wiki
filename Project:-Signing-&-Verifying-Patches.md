**NOTE:** after signing an XML file, changing even a single letter in that file will invalidate its signature. Thus, if you change your VersionInfo and/or PatchInfo'es after signing them, you need to sign them again.

# Signing VersionInfo and/or PatchInfo's

## [Via the console app](About-the-Console-App)

Use the `Patcher project_sign_xmls` command. It takes the following arguments:

- **projectRoot:** path of the project's directory
- **ignoreVersionInfo:** (*optional*)(**_flag_**) VersionInfo will not be signed
- **ignorePatchInfos:** (*optional*)(**_flag_**) PatchInfo'es will not be signed
- **silent:** (*optional*)(**_flag_**) progress will not be logged to the console

**Example:** `Patcher project_sign_xmls -projectRoot="C:\MyProject"`

## Via Scripting API

**Namespace:** SimplePatchToolCore and SimplePatchToolSecurity

```csharp
bool signVersionInfo = true;
bool signPatchInfos = true;

ProjectManager project = new ProjectManager( projectRoot );

// For this to work, you must have called the SecurityUtils.CreateRSAKeyPairInDirectory function 
// when the project was created (if you created the project via Scripting API)
SecurityUtils.SignXMLsWithKeysInDirectory( project.GetXMLFiles( signVersionInfo, signPatchInfos ), project.utilitiesPath );
```

## [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

![unity-create-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/Images/editor-window.png)

Simply open the **Window-Simple Patch Tool** window, enter an empty directory's path and click **Sign XMLs**.

# Verifying VersionInfo and/or PatchInfo's

You are recommended to verify your XML files' signatures to see if they were signed properly before using them.

## [Via the console app](About-the-Console-App)

Use the `Patcher project_verify_xmls` command. It takes the following arguments:

- **projectRoot:** path of the project's directory
- **ignoreVersionInfo:** (*optional*)(**_flag_**) VersionInfo will not be verified
- **ignorePatchInfos:** (*optional*)(**_flag_**) PatchInfo'es will not be verified
- **silent:** (*optional*)(**_flag_**) progress will not be logged to the console

**Example:** `Patcher project_verify_xmls -projectRoot="C:\MyProject"`

## Via Scripting API

**Namespace:** SimplePatchToolCore and SimplePatchToolSecurity

```csharp
bool verifyVersionInfo = true;
bool verifyPatchInfos = true;
string[] invalidXmls;

ProjectManager project = new ProjectManager( projectRoot );
if( !SecurityUtils.VerifyXMLsWithKeysInDirectory( project.GetXMLFiles( verifyVersionInfo, verifyPatchInfos ), project.utilitiesPath, out invalidXmls ) )
{
	Console.WriteLine( "The following XMLs could not be verified:" );
	for( int i = 0; i < invalidXmls.Length; i++ )
		Console.WriteLine( invalidXmls[i] );
}
else
	Console.WriteLine( "All XMLs are verified..." );
```

## [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

![unity-create-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/Images/editor-window.png)

Simply open the **Window-Simple Patch Tool** window, enter an empty directory's path and click **Verify Signed XMLs**.