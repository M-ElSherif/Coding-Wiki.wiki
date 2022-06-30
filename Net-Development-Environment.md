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





