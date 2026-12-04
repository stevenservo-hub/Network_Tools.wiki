# Overview

Network Tools is a PowerShell 7 module for everyday network checks and lab tasks. It runs cross platform on Windows and Linux.

## Commands

The module exports ten commands. Nine are network tools; the tenth starts a browser UI for those nine.

| Command | Alias | Group | What it does | Guide |
|---|---|---|---|---|
| `Invoke-BandwidthTest` | `Invoke-BWTest` | Measure | Measures sustainable throughput between peers in both directions, with packet loss, round-trip time, and jitter. | [Bandwidth test](Invoke-BandwidthTest) |
| `Invoke-BandwidthMonitor` | `Invoke-BwMon` | Measure | Live, htop-style SNMP bandwidth and error-counter monitor for every interface on a device. | [Bandwidth monitor](Invoke-BandwidthMonitor) |
| `Get-SnmpInterface` | | Measure | Reads interface inventory plus traffic, error, and discard counters over SNMP v1/v2c/v3, optionally sampling rates. | [SNMP interfaces](Get-SnmpInterface) |
| `Invoke-NetworkScan` | | Discover | Parallel ping sweep that returns each host's IP address, MAC address, latency, and optional hostname and MAC vendor as soon as it is discovered. | [Network scan](Invoke-NetworkScan) |
| `Invoke-DnsQuery` | | Discover | Compares answers across DNS resolvers and traces delegations from the root servers. | [DNS client](Invoke-DnsQuery) |
| `Test-TcpPort` | | Discover | Tests TCP connectivity to one or more ports with timeout and latency details. | [TCP ports](Test-TcpPort) |
| `Resolve-MacVendor` | | Utilities | Normalizes MAC addresses and maps OUI prefixes to likely vendors. | [MAC lookup](Resolve-MacVendor) |
| `Convert-FromCidr` | | Utilities | Converts CIDR notation into a dotted subnet mask. | [CIDR calculator](Convert-FromCidr) |
| `Send-Stimulus` | `Send-InterfaceStimulus` | Utilities | Sends UDP broadcast traffic from a chosen local interface and source port. | [UDP stimulus](Send-Stimulus) |
| `Start-NetworkToolsWebUI` | | | Browser alternative to the terminal for the nine tools above. | [Web UI](Web-UI) |

The groups match the sections of the web UI's tool menu.

## Repository layout

| Path | Contents |
|---|---|
| `Network-Tools.psd1` | Module manifest: version, exported functions and aliases, PowerShell 7.0 minimum. |
| `Network-Tools.psm1` | All module code, including the SNMP client, the bandwidth test engine, and the web UI server. |
| `Network-Tools.Format.ps1xml` | Default table formatting for the module's output objects. |
| `data/oui-map.csv` | Local OUI-to-vendor map used by `Resolve-MacVendor` and `Invoke-NetworkScan -ResolveMacVendor`. |
| `web/` | Static web UI (`index.html`, `app.js`, `app.css`) and `tools.json`, which describes each tool's form fields and result columns. |
| `scripts/` | Maintenance scripts: OUI map refresh and PowerShell Gallery publishing. See [Contributing](Contributing#maintenance-scripts). |
| `tests/` | Pester suite, loopback SNMP test agent, and bandwidth link and smoke tests. See [CI and testing](CI-and-Testing). |
| `.github/workflows/` | GitHub Actions workflows `ci.yml` and `bandwidth-smoke.yml`. |

## How it fits together

- Every tool is an ordinary PowerShell function that writes objects to the pipeline, so results can be filtered, sorted, and exported with standard cmdlets.
- The SNMP tools (`Get-SnmpInterface`, `Invoke-BandwidthMonitor`) use a built-in SNMP v1/v2c/v3 client; no external SNMP library is required.
- `Invoke-BandwidthTest` runs on both endpoints and talks to its peers over TCP and UDP (port 5301 by default).
- `Start-NetworkToolsWebUI` serves the `web/` folder on IPv4 loopback and runs the same commands in the PowerShell process, streaming results to the browser.

## Next steps

- [Setup](Setup) to install and import the module.
- [Web UI](Web-UI) to use the tools from a browser.
