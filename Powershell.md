# Documentation

[PS Official Documentation](https://docs.microsoft.com/en-us/powershell/scripting/how-to-use-docs?view=powershell-7.2)

[PS Punctuation Chart](https://github.com/M-ElSherif/Coding-Wiki/files/8584836/PSPunctuationWallChart_1_0_4.pdf)

# Help

Example:

- Get help on converting to Html

```powershell
help html
```

Example

- Get help on cmdlets to redirect output to file or printer

```powershell
get -command -noun file, printer
```
# Killing a task
Get the process number (PID) from task manager

```powershell
taskkill /f /PID 7632
```

# Controlling task running

The service names will be manually obtained from Task Manager → Services

```powershell
$awsServiceId = '00'
$testnjServiceId = '01'
$awsPath = 'C:\Program Files\Phreesia\Phreesia Integration Client\Phreesia Integration Client Service AWS eCW\'
$testnjPath = 'C:\Program Files\Phreesia\Phreesia Integration Client\Phreesia Integration Client Service TESTNJ eCW\'
$path = $testnjPath
$serviceId = $testnjServiceId
$commandList = New-Object System.Collections.Generic.List[System.Object]

switch ($args) {
    'start'{
        $commandList.Add('Start-Service')
    }
    'stop' {
        $commandList.Add('Stop-Service')
    }
    'restart' {
        $commandList.Add('Restart-Service')
    }
    'aws' {
        $serviceId = $awsServiceId
        $path = $awsPath
    }
    'test' {
        $serviceId = $testnjServiceId
        $path = $testnjPath
    }
    'ic' {
        $commandList.Add('"Phreesia ' + $serviceId + ' Integration Client Service"')
    }
    'watchdog' {
        $commandList.Add('"Phreesia ' + $serviceId + ' Integration Client Watchdog Service"')
    }
    'iclog' {
        $fullPath = $path + 'IntegrationService\PhreesiaServiceLog.txt'
        Get-Content $fullPath -Wait -Tail 10
    }
    'watchdoglog' {
        $fullPath = $path + 'WatchDogService\PhreesiaWatchDogServiceLog.txt'
        Get-Content $fullPath -Wait -Tail 10
    }
}

$command = [string]::Join(' ', $commandList)
Invoke-Expression $command
```

This script allows for running of any service as per provided arguments

Example:

```powershell
.\iccontrol.ps1 'stop' 'test' 'ic' 'iclog'
```

# Performing Web API calls / requests

- [Invoke-WebRequest or Invoke-RestMethod](https://www.truesec.com/hub/blog/invoke-webrequest-or-invoke-restmethod)
- Can use `Invoke-RestMethod` or `Invoke-WebRequest`
- `Invoke-RestMethod` is perfect for quick APIs that have no special response information such as Headers or Status Codes, whereas `Invoke-WebRequest` gives you full access to the Response object and all the details it provides.
- Regarding json body content, it can be provided as a string, or defined as a data structure then converted to json 
- Using data-structure to json approach was not reliable, so string approach used instead

```powershell
$bridgeInfoUrl = "${bamboo.bridgeInfoEndpoint}"
$bearerToken = "${bamboo.secretBearerToken}"
$currentVersion = ${bamboo.currentBridgeVersion}
$prevVersion = ${bamboo.prevBridgeVersion}
$siteServiceKey = "${bamboo.secretSiteServiceKey}"
$subscriberKey = "${bamboo.secretSubscriberKey}"
 
function Stop-Build {
    $stopUrl = "${bamboo.base.url}/rest/api/latest/queue/${bamboo.jira.projectKey}-${bamboo.buildKey}-${bamboo.buildNumber}?stage&executeAllStages"
    Invoke-WebRequest -Headers @{"Authorization"= "Bearer " + $bearerToken} -Method 'DELETE' -Uri $stopUrl
}
 
try {
    <# GetBridgeInfo API call #>
    Write-Host "Detecting Bridge version change..."
    $bridgeHeaders = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $bridgeHeaders.Add("Content-Type", "application/json")
    $bridgeBody = "{
        `"Authentication`": {
        `"SiteServiceKey`": `"$($siteServiceKey)`",
        `"SubscriberKey`": `"$($subscriberKey)`"
        }
        }"
    $bridgeResponseJSON = Invoke-WebRequest -Method 'POST' -Uri $bridgeInfoUrl -Body $bridgeBody
    $bridgeResponse = ConvertFrom-Json $bridgeResponseJSON
     
    Write-Host "Current bridge version: " ${bamboo.currentBridgeVersion}
    Write-Host "Bridge version detected from endpoint: " $bridgeResponse.moduleVersion
    Write-Host "Bridge version  deployment date: " $bridgeResponse.deploymentDate
}
catch {
    Write-Host "Unable to retrieve Bridge info: $($PSItem.ToString())"
    Write-Host "Stopping build..."
    Stop-Build
}
 
<# If a new version is NOT detected, end build execution. Else proceed and update bridge version variable #>
if ([int]$bridgeResponse.moduleVersion -eq  ${bamboo.currentBridgeVersion}) {
    Write-Host "No new bridge version detected -- stopping build..."
    Stop-Build
}
else {
    try {
        Write-Host "New version detected. Updating bridge version and running automation tests..."
        $prevBridgeVersion = $currentVersion
        $currentBridgeVersion = $bridgeResponse.moduleVersion
        $pathPrev = 'bambooVariables.prevBridgeVersion'
        $pathCurrent = 'bambooVariables.currentBridgeVersion'
        $Utf8NoBomEncoding = New-Object System.Text.UTF8Encoding($False)
        [System.IO.File]::WriteAllLines($pathCurrent, $currentBridgeVersion, $Utf8NoBomEncoding)
        [System.IO.File]::WriteAllLines($pathPrev, $prevBridgeVersion, $Utf8NoBomEncoding)
    }
    catch [System.IO.IOException] {
        Write-Host "Error encountered while attempting to update the bridge version plan variables: $($PSItem.ToString())"
        Write-Host "Stopping build..."
        Stop-Build
    }
}
```
# Splatting 

[Splatting](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_splatting?view=powershell-7.2_)

Describes how to use splatting to pass parameters to commands in Powershell

```powershell
$HashArguments = @{
  Path = "test.txt"
  Destination = "test2.txt"
  WhatIf = $true
}
Copy-Item @HashArguments
```

# Create a cd alias in powershell

```powershell
function cdt { set-location "F:\a" }
```

# TODO

- Work through learning powershell https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/00-introduction?view=powershell-7.2
