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
Write-Host "Detecting Bridge version change..."

$url = "https://services.lkcloud.com/LKBridge/GetBridgeInfo"
$siteServiceKey = "2f639c32-f2aa-44d0-a93e-8571c8e70880"
$subscriberKey = "337de041-8df8-43ab-ba96-b6484391eb22"

$headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
$headers.Add("Content-Type", "application/json")

<# Alternative approach
$body = "{
`"Authentication`": {
`"SiteServiceKey`": `"$($siteServiceKey)`",
`"SubscriberKey`": `"$($subscriberKey)`"
}
}"
#>

$body = @{Authentication = 
    @{
        SiteServiceKey = $($siteServiceKey)
        SubscriberKey = $($subscriberKey)
     }
}

$bodyJSON = $body | ConvertTo-Json

$response = Invoke-WebRequest -Headers $headers -Method 'POST' -Uri $url -Body $bodyJSON

$responseConverted = ConvertFrom-Json $response

Write-Host "Bridge version detected: "$responseConverted.moduleVersion
Write-Host "Deployment date: "$responseConverted.deploymentDate
```
