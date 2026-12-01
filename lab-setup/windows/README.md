# Windows 11 — the endpoint

The Windows box where I practise Event Logs, Sysmon and the Wazuh agent. Most real SOC alerts come from Windows.

## Links

| Link | What |
| --- | --- |
| https://docs.getutm.app/guides/windows/ | UTM's step-by-step Windows 11 ARM guide (download + guest tools) |
| https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon | Sysmon download (Microsoft) |
| https://github.com/SwiftOnSecurity/sysmon-config | Community Sysmon config to use |

## Install

- UTM runs **Windows 11 for ARM** virtualized at near-native speed on Apple Silicon.
- Easiest path: follow UTM's guide above — it walks through getting the Windows 11 ARM image and installing the SPICE guest tools (for clipboard, display, drivers).

## Settings

- Mode: **Virtualize** (Windows 11 ARM)
- RAM: 4 GB · CPU: 2–4 cores · Disk: 64 GB

## After install

Set up logging as in [`../../road-to-soc/lessons/05-windows-logs.md`](../../road-to-soc/lessons/05-windows-logs.md):

- Install **Sysmon** with the SwiftOnSecurity config
- Turn on **PowerShell script-block logging**
- Install the **Wazuh agent** and forward the Sysmon + PowerShell channels

> Hypervisor setup: [`../UTM/`](../UTM/)
