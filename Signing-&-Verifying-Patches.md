As an additional layer of security against man-in-the-middle attacks, you can sign your *VersionInfo* and/or *PatchInfo* files. Then, while patching your app, you can verify their signatures to make sure that they are genuine. This will ensure that the hashes and filesizes stored in these files are not tampered with; which, in turn, makes it possible to detect whether or not downloaded patch files are genuine.

**Signing & verifying your patches is optional but is highly recommended**. To use the built-in functions to sign/verify your patches, you must first [generate an RSA key pair](Generating-RSA-Key-Pair).

## A. Signing Patches

**IMPORTANT:** if you change the contents of an xml file after signing it, you have to sign it again. Otherwise, the signature will no longer be valid.

### [Via the console app](About-the-Console-App)

To sign the `VersionInfo.info` file or a `{version1}__{version2}.info` file (i.e. *PatchInfo* file), use the `Patcher sign_xml` command:

- **xml:** path of the xml file to sign
- **key:** path of the **private** RSA key

**Example:** `Patcher sign_xml -xml="C:\Users\USERNAME\Desktop\PatchFiles\VersionInfo.info" -key="C:\Users\USERNAME\Desktop\RSA_private"`

### Via Scripting API

**Namespace:** SimplePatchToolSecurity

`static void XMLSigner.SignXMLFile( string xmlPath, string rsaPrivateKey )`: signs an xml file with the provided private RSA key. Note that **rsaPrivateKey** should hold the contents of the private key as a raw string (i.e. don't pass the path of the key here)

**Example code:** [SimplePatchToolConsoleApp.Program.SignXML](https://github.com/yasirkula/SimplePatchTool/blob/master/Extras/SimplePatchToolConsoleApp/Program.cs)

### [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

Open **Window-Simple Patch Tool** window and switch to the **SECURITY** tab:

![unity-security-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/Images/editor-window-security.png)

Fill in the *XML file* and *Private RSA Key* parameters (they correspond to the *xml* and *key* arguments mentioned in the [console app section](#via-the-console-app)) and click the **Sign XML** button.

### Via a custom function

If you want, you can implement your own logic to sign/verify or even encrypt/decrypt the patch files. SimplePatchTool doesn't need to know how you sign or encrypt these files, so feel free to use any code/application for this job.

## B. Verifying Patches

### [Via the console app](About-the-Console-App)

To test whether or not an xml file is signed successfully, use the `Patcher verify_xml` command:

- **xml:** path of the signed xml file
- **key:** path of the **public** RSA key

**Example:** `Patcher verify_xml -xml="C:\Users\USERNAME\Desktop\PatchFiles\VersionInfo.info" -key="C:\Users\USERNAME\Desktop\RSA_public"`

### Via Scripting API

**Namespace:** SimplePatchToolSecurity

`static bool XMLSigner.VerifyXMLFile( string xmlPath, string rsaPublicKey )`: verifies the signature of an xml file with the provided public RSA key (it must be in raw string format). Returns *false*, if the xml file is not genuine

`static bool XMLSigner.VerifyXMLContents( string xml, string rsaPublicKey )`: verifies the signature of a raw xml string with the provided public RSA key (in raw string format). To verify *VersionInfo* and/or *PatchInfo* files while actually patching your app, you have to introduce this function to SimplePatchTool (see *UseVersionInfoVerifier* and *UsePatchInfoVerifier* functions [here](Integrating-SimplePatchTool#configuring-simplepatchtool))

**Example code:** [SimplePatchToolConsoleApp.Program.VerifyXML](https://github.com/yasirkula/SimplePatchTool/blob/master/Extras/SimplePatchToolConsoleApp/Program.cs)

### [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

Open **Window-Simple Patch Tool** window and switch to the **SECURITY** tab:

![unity-security-tab](https://raw.githubusercontent.com/yasirkula/UnitySimplePatchTool/master/Images/editor-window-security.png)

Fill in the *XML file* and *Public RSA Key* parameters (they correspond to the *xml* and *key* arguments mentioned in the [console app section](#via-the-console-app-1)) and click the **Verify XML** button.

### Via a custom function

Simply introduce your own xml verification/decryption function to SimplePatchTool via the [*UseVersionInfoVerifier* and/or *UsePatchInfoVerifier* functions](Integrating-SimplePatchTool#configuring-simplepatchtool).