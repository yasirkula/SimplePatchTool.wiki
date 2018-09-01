Welcome to SimplePatchTool's wiki! You are recommended to take a look at the [Glossary](Glossary) before navigating around.

## Project Structure

**SimplePatchTool.sln** consists of 4 projects:

- **SimplePatchToolCore:** the main module, all the core logic (e.g. creating/applying patches, localization) is implemented here
- **SimplePatchToolSecurity**: contains functions to sign/verify XML files and generate *RSA* key pair. This module requires [additional NuGet package(s)](https://www.nuget.org/packages/System.Security.Cryptography.Xml/) for *.NET Standard 2.0* compatibility
- **SimplePatchToolSelfPatcher**: an example implementation of a console-based self patcher executable. It can be used when you want to self patch your launcher/app but don't want to create a custom UI for the self patcher
- **SimplePatchToolConsoleApp**: console app that is used throughout this wiki. It uses *SimplePatchToolCore* and *SimplePatchToolSecurity* modules