**NOTE:** the public key is usually embedded into the application (e.g. it can be stored in a string constant) but the private key must be stored in a safe location. If private key is compromised, then we can no longer assume that the xml files are signed by a trusted party.

## [Via the console app](About-the-Console-App)

<details><summary><i>Click here to show/hide</i></summary><p>

If you've created your project with the console app, then an RSA key pair is automatically generated for you inside your project's `Other` directory: `public.key` (public RSA key) and `private.key` (private RSA key).

If you haven't created a project yet, then you can [do so now](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create) or use the [legacy method](https://github.com/yasirkula/SimplePatchTool/wiki/Legacy:-Generating-RSA-Key-Pair) to generate your RSA key pair.
</p></details>

## Via Scripting API

<details><summary><i>Click here to show/hide</i></summary><p>

**Namespace:** SimplePatchToolCore and SimplePatchToolSecurity

```csharp
ProjectManager project = new ProjectManager( projectRoot );
SecurityUtils.CreateRSAKeyPairInDirectory( project.utilitiesPath );
```
</p></details>

## [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

<details><summary><i>Click here to show/hide</i></summary><p>

If you've created your project with the Unity plugin, then an RSA key pair is automatically generated for you inside your project's `Other` directory: `public.key` (public RSA key) and `private.key` (private RSA key).

If you haven't created a project yet, then you can [do so now](https://github.com/yasirkula/SimplePatchTool/wiki/Project:-Create) or use the [legacy method](https://github.com/yasirkula/SimplePatchTool/wiki/Legacy:-Generating-RSA-Key-Pair) to generate your RSA key pair.
</p></details>