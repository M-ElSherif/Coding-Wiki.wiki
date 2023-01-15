# MSBuild

[MSBuild Explained](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2022)

[msbuildtasks](https://github.com/loresoft/msbuildtasks#getting-started)

## How MSBuild builds projects

https://docs.microsoft.com/en-us/visualstudio/msbuild/build-process-overview?view=vs-2022

## Running `msbuild` locally on Powershell / CMD

[Run msbuild from command line](https://stackoverflow.com/a/12608705)

To enable msbuild in Command Prompt, you simply have to add the directory of the msbuild.exe install on your machine to the PATH environment variable.

**VS 2022 Pro**

```
Path: `C:\Program Files\Microsoft Visual Studio\2022\Professional\MSBuild\Current\Bin`
```

Alternatively, use `Invoke-MsBuild`:

[Invoke-MsBuild](https://www.powershellgallery.com/packages/Invoke-MsBuild/2.7.1)

# App.config

## .NET Framework

[Add config file to C# project](https://docs.microsoft.com/en-us/visualstudio/ide/how-to-add-app-config-file?view=vs-2022)

[Configuration file schema](https://docs.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/)

[Use Visual C# to store and retrieve custom information from an application configuration file](https://docs.microsoft.com/en-us/troubleshoot/developer/visualstudio/csharp/language-compilers/store-custom-information-config-file)

Configuration files are standard XML files that you can use to change settings and set policies for your apps.

Example `App.config` file:

```XML
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <appSettings>
        <add key="Key0" value="0" />
        <add key="Key1" value="1" />
        <add key="Key2" value="2" />
    </appSettings>
</configuration>
```

Use `ConfigurationManager` class to get config file data

```C#
sAttr = ConfigurationManager.AppSettings.Get("Key0");
```

## **.NET Core**

`System.Configuration.ConfigurationManager` not readily available. Must get Nuget package for this extension.

https://www.nuget.org/packages/System.Configuration.ConfigurationManager/

### **Troubleshooting**

For test projects, you will run into an issue where the `App.config` file is not identified. The following helps correct the name of the config file to work within the test project.

Reference: https://stackoverflow.com/a/59260475

After adding the manual `App.config` file to the project, add the following build target to the `cs.proj` file. This will copy the `App.config` file to the output directory and rename it accordingly to be read by the `dotnet test run`

```XML
<Target Name="CopyCustomContent" AfterTargets="AfterBuild">
    <!-- Command Line (dotnet test) -->
    <Copy SourceFiles="App.config" DestinationFiles="$(OutDir)\testhost.dll.config" />
    <!-- Visual Studio Test Explorer -->
    <Copy SourceFiles="App.config" DestinationFiles="$(OutDir)\testhost.x86.dll.config" />
</Target>
```

## **Adding App Version to User-Agent Request Header**

The goal is to add the application's version, which in this case is the Bamboo build number, and set it to the `User-agent` request header for outgoing HTTP calls. 

...

# **Publishing Application Locally**

## Visual Studio

The following instructions provide the general steps to publish the tool into an executable file on the desired local folder using Visual Studio 2022. 

[Publish an application using VS](https://docs.microsoft.com/en-us/dotnet/core/tutorials/publishing-with-visual-studio?pivots=dotnet-6-0)

Changes are made to the publish profile settings however to produce a single file .exe that has a target runtime of "win-x64". Refer to the below image for the Profile settings.

Example additions to `.csproj` file to alter publishing options:

```XML
...
<PropertyGroup>
	<OutputType>WinExe</OutputType>
	<TargetFramework>net6.0-windows</TargetFramework>
	<Nullable>enable</Nullable>
	<UseWindowsForms>true</UseWindowsForms>
	<ImplicitUsings>enable</ImplicitUsings>
	<StartupObject>CreateApptsUtilityGUI.Program</StartupObject>
	<PublishSingleFile>true</PublishSingleFile>
	<DebugType>embedded</DebugType>
</PropertyGroup>
...
```

## VS Code
Using a new Powershell instance within the VS Code Terminal window, or externally, navigate the current directory containing the startup project and run the following command:

This will clean the release files compiled and generated and will then proceed to publish the application in release configuration:

```PS
dotnet clean --configuration Release; dotnet publish --arch x64 --configuration Release
```
More info here:

[Publish a .NET console application using Visual Studio Code](https://docs.microsoft.com/en-us/dotnet/core/tutorials/publishing-with-visual-studio-code?pivots=dotnet-6-0)

[dotnet publish command](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish)

# TODO
- Notes on building project locally using msbuild (Build.proj file, MSBuild community tasks, example target task, the build_psscript)
- Notes on Build.proj schema and links to the schema attributes that can be used
- Add notes about assemblyinfo file and the example of adding an app version to User-agent request header



