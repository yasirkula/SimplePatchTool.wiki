## Via Console Application

Use the `Patcher generate_rsa_key_pair` command:

- **private:** the filepath that the private RSA key will be generated at
- **public:** the filepath that the public RSA key will be generated at

**Example:** `Patcher generate_rsa_key_pair -private="C:\Users\USERNAME\Desktop\RSA_private" -public="C:\Users\USERNAME\Desktop\RSA_public"`

## Via Scripting API

**Namespace:** SimplePatchToolSecurity

`static void SecurityUtils.CreateRSAKeyPair( out string publicKey, out string privateKey )`: creates public and private RSA keys and returns them as raw strings (i.e. it doesn't save the keys to text files)

**Example code:** [SimplePatchToolConsoleApp.Program.GenerateRSAKeyPair](https://github.com/yasirkula/SimplePatchTool/blob/master/SimplePatchToolConsoleApp/Program.cs)

**NOTE:** After generating an RSA key pair, feel free to distribute the public key with your application in any way you want (e.g. you can copy&paste its contents to a string constant) because you'll using it to verify the xml files. But make sure to store the private key in a safe location and don't share it with unknown parties.