## [Via the console app](About-the-Console-App)

If you've created your project with the console app, then an RSA key pair is automatically generated for you.

## Via Scripting API

**Namespace:** SimplePatchToolCore and SimplePatchToolSecurity

```csharp
ProjectManager project = new ProjectManager( projectRoot );
SecurityUtils.CreateRSAKeyPairInDirectory( project.utilitiesPath );
```

## [Via Unity plugin](https://github.com/yasirkula/UnitySimplePatchTool)

If you've created your project with the Unity plugin, then an RSA key pair is automatically generated for you.