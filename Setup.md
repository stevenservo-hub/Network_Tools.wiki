# Setup

## Requirements

- PowerShell 7 or later (the manifest sets `PowerShellVersion = '7.0'`; `Invoke-NetworkScan` relies on `ForEach-Object -Parallel`).
- Windows or Linux.

These requirements describe the source on `main`. PowerShell Gallery release 1.2.0 requires PowerShell 7.2 or later.

Some tasks have additional requirements:

- `Invoke-BandwidthMonitor` draws a full-screen dashboard and needs an interactive terminal. Use `-AsObject` for scripted output.
- `Invoke-BandwidthTest` throughput accounting can use packet capture, and capture access can depend on privileges. Without it, socket counters are used. See [Bandwidth test](Invoke-BandwidthTest#reading-and-saving-results).
- `Resolve-MacVendor -UseOnlineApi` needs outbound HTTPS access to the lookup API.

## Get the module

Clone the repository:

```powershell
git clone https://github.com/stevenservo-hub/Network_Tools.git
cd Network_Tools
```

A `Network-Tools` package is also published to the PowerShell Gallery, but published versions can lag behind `main`. This manual describes the code on `main`.

## Import the module

Import the manifest from the repository folder:

```powershell
Import-Module ./Network-Tools.psd1 -Force
```

Importing `Network-Tools.psm1` directly also works:

```powershell
Import-Module .\Network-Tools.psm1 -Force
```

Importing the manifest also loads the format file and exports only the public commands and aliases listed in [Overview](Overview#commands).

Check what was loaded:

```powershell
Get-Command -Module Network-Tools
Get-Help Invoke-BandwidthTest -Full
```

Every command has comment-based help, so `Get-Help <command> -Full` lists all parameters and examples.

## Launch the web UI

```powershell
Import-Module ./Network-Tools.psd1
Start-NetworkToolsWebUI
```

See [Web UI](Web-UI) for options.

## Run the tests

See [CI and testing](CI-and-Testing#running-the-pester-suite-locally).
