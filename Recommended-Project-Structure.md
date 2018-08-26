If your project has a self patcher, it is recommended that you put it inside a subdirectory called *SPPatcher* (determined by *PatchParameters.SELF_PATCHER_DIRECTORY*) in your application directory, together with any of its dependencies. SimplePatchTool will always patch the contents of this directory manually (without using the self patcher). This way, you will be able to patch the self patcher itself.

If you are planning to use a small launcher app that will update and launch the main app, but also planning to support self patching for the launcher, then it is recommended that you put your main app and files that are used by it inside a subdirectory in your application directory. You can name this directory as you wish (let's say *MainApp*). Then, add `MainApp/` to the ignored paths of the launcher's patch. This way, MainApp will not be seen as an obsolete directory while self patching the launcher and files inside it will not be included in the launcher's patch. While creating patches for the main app or updating the main app from the launcher, use `{APPLICATION_DIRECTORY}\MainApp` as the root path. In conclusion:

- put main app with all its files inside a subdirectory (e.g. *MainApp*)
- put self patcher executable inside *SPPatcher* subdirectory
- create two patches: one for the launcher and one for the main app
- add `MainApp/` to the ignored paths of the launcher's patch
- use `{APPLICATION_DIRECTORY}\MainApp` as root path while creating the main app's patch and/or updating the main app
- inside your launcher, first check if a new version of the launcher is available. If so, patch it using self patching
- if launcher is up-to-date, check if a new version of the main app is available. If so, patch it without using self patching