## Signing Patches

**IMPORTANT:** after signing an XML file, changing even a single letter in that file will invalidate its signature. Thus, if you change your VersionInfo and/or PatchInfo'es after signing them, you need to sign them again.

### [Via the console app](About-the-Console-App)

<details><summary><i>Click here to show/hide</i></summary><p>

To sign the `VersionInfo.info` file or a `{version1}__{version2}.info` file (i.e. *PatchInfo* file), use the `Patcher sign_xml` command:

- **xml:** path of the xml file to sign
- **key:** path of the **private** RSA key

**Example:** `Patcher sign_xml -xml="C:\Users\USERNAME\Desktop\PatchFiles\VersionInfo.info" -key="C:\Users\USERNAME\Desktop\private.key"`
</p></details>

### Via Scripting API

<details><summary><i>Click here to show/hide</i></summary><p>

**Namespace:** SimplePatchToolSecurity

`static void XMLSigner.SignXMLFile( string xmlPath, string rsaPrivateKey )`: signs an xml file with the provided private RSA key. Note that **rsaPrivateKey** should hold the contents of the private key as a raw string (i.e. don't pass the path of the key here)

**Example code:** [SimplePatchToolConsoleApp.Program.SignXML](https://github.com/yasirkula/SimplePatchTool/blob/master/Extras/SimplePatchToolConsoleApp/Program.cs)
</p></details>

### [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

<details><summary><i>Click here to show/hide</i></summary><p>

Open **Window-Simple Patch Tool** window, click the **Open Legacy Window** button and switch to the **SECURITY** tab:

![unity-security-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/.github/Images/editor-window-legacy-security.png)

Fill in the *XML file* and *Private RSA Key* parameters (they correspond to the *xml* and *key* arguments mentioned in the [console app section](#via-the-console-app)) and click the **Sign XML** button.
</p></details>

## Verifying Patches

To verify the VersionInfo and/or PatchInfo files while patching the application, make sure to register to SimplePatchTool's [*UseVersionInfoVerifier*](Integrating-SimplePatchTool#configuring-simplepatchtool)/[*UsePatchInfoVerifier*](Integrating-SimplePatchTool#configuring-simplepatchtool) functions with `XMLSigner.VerifyXMLContents(string xml, string rsaPublicKey)`. Which means that you need to embed your public RSA key into your application (you can store it in a public string constant, for example).

Prior to publishing a new patch with signed XMLs, you are recommended to verify your XML files' signatures using one of the following methods:

### [Via the console app](About-the-Console-App)

<details><summary><i>Click here to show/hide</i></summary><p>

To test whether or not an xml file is signed successfully, use the `Patcher verify_xml` command:

- **xml:** path of the signed xml file
- **key:** path of the **public** RSA key

**Example:** `Patcher verify_xml -xml="C:\Users\USERNAME\Desktop\PatchFiles\VersionInfo.info" -key="C:\Users\USERNAME\Desktop\public.key"`
</p></details>

### Via Scripting API

<details><summary><i>Click here to show/hide</i></summary><p>

**Namespace:** SimplePatchToolSecurity

`static bool XMLSigner.VerifyXMLFile( string xmlPath, string rsaPublicKey )`: verifies the signature of an xml file with the provided public RSA key (it must be in raw string format). Returns *false*, if the xml file is not genuine

`static bool XMLSigner.VerifyXMLContents( string xml, string rsaPublicKey )`: verifies the signature of a raw xml string with the provided public RSA key (in raw string format)

**Example code:** [SimplePatchToolConsoleApp.Program.VerifyXML](https://github.com/yasirkula/SimplePatchTool/blob/master/Extras/SimplePatchToolConsoleApp/Program.cs)
</p></details>

### [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

<details><summary><i>Click here to show/hide</i></summary><p>

Open **Window-Simple Patch Tool** window, click the **Open Legacy Window** button and switch to the **SECURITY** tab:

![unity-security-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/.github/Images/editor-window-legacy-security.png)

Fill in the *XML file* and *Public RSA Key* parameters (they correspond to the *xml* and *key* arguments mentioned in the [console app section](#via-the-console-app-1)) and click the **Verify XML** button.
</p></details>