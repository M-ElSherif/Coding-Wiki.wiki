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
