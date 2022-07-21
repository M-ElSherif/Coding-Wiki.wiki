[MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2022)

[msbuildtasks](https://github.com/loresoft/msbuildtasks#getting-started)

## How MSBuild builds projects

https://docs.microsoft.com/en-us/visualstudio/msbuild/build-process-overview?view=vs-2022

## Running `msbuild` locally on Powershell / CMD

[run msbuild from command line](https://stackoverflow.com/questions/6319274/how-do-i-run-msbuild-from-the-command-line-using-windows-sdk-7-1)

To enable msbuild in Command Prompt, you simply have to add the directory of the msbuild.exe install on your machine to the PATH environment variable.

**VS 2022 Pro**

```
Path: `C:\Program Files\Microsoft Visual Studio\2022\Professional\MSBuild\Current\Bin`
```

Alternatively, use `Invoke-MsBuild`:

[Invoke-MsBuild](https://www.powershellgallery.com/packages/Invoke-MsBuild/2.7.1)

## Adding App Version to User-Agent Request Header

The goal is to add the application's version, which in this case is the Bamboo build number, and set it to the `User-agent` request header for outgoing HTTP calls. 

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

## .NET Core

`System.Configuration.ConfigurationManager` not readily available. Must get Nuget package for this extension.

https://www.nuget.org/packages/System.Configuration.ConfigurationManager/

### Troubleshooting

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

## Adding App Version to User-Agent Request Header

The goal is to add the application's version, which in this case is the Bamboo build number, and set it to the `User-agent` request header for outgoing HTTP calls. 

# TODO
- Notes on building project locally using msbuild (Build.proj file, MSBuild community tasks, example target task, the build_psscript)
- Add notes about assemblyinfo file and the example of adding an app version to User-agent request header



