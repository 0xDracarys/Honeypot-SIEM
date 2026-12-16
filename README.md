# Honeypot-SIEM

Azure Sentinel (SIEM) honeypot lab: a live Windows VM exposed to RDP brute-force
attacks, with a custom PowerShell script that parses failed-logon events
(Event ID 4625), enriches attacker IPs with geolocation, and plots them on an
Azure Sentinel world map.

![World map of incoming RDP attacks after 24 hours](docs/screenshot.png)

## How it works

1. `Sentinel-Lab/Custom_Security_Log_Exporter.ps1` reads failed RDP logons from
   Windows Event Viewer (Security log, Event ID 4625).
2. Each attacker IP is looked up via the ipgeolocation.io API.
3. Enriched records (`latitude, longitude, username, sourcehost, country, ...`)
   are written to a custom log ingested by Azure Sentinel / Log Analytics.
4. Sentinel plots the attacks on a world map (above: 24 hours of live attacks).

![Failed RDP event enriched with IP geolocation](docs/rdp-geolocation.png)

## Contents

- `Sentinel-Lab/Custom_Security_Log_Exporter.ps1` — the exporter script
- `Sentinel-Lab/BRUTE_FORCE_ACTUAL.log` — captured enriched log from the lab
- [YouTube demonstration (@16:20)](https://youtu.be/RoZeVbbZ0o0?t=980)

## Setup notes

- Windows VM + Azure Sentinel workspace required; the script does not run on Linux.
- Set your ipgeolocation.io key via environment variable — never commit it:

  ```powershell
  $env:IPGEOLOCATION_API_KEY = "<your-key>"
  .\Sentinel-Lab\Custom_Security_Log_Exporter.ps1
  ```

> Security: an earlier revision committed a real API key in the script.
> Rotate/revoke that key and keep the replacement in the environment only.
