# Lab setup

How to build the lab: UTM/hypervisor, Kali, Ubuntu, Metasploitable2 and Windows, with download links and settings. Pick the file for your host machine.

## Files

| File | For |
| --- | --- |
| [`vm-os/mac.md`](vm-os/mac.md) | **MacBook (Apple Silicon)** — ARM64 images + UTM. This is my setup. |
| [`vm-os/windows.md`](vm-os/windows.md) | **Windows PC (Intel/AMD)** — VirtualBox/VMware + prebuilt Intel images |

## The lab at a glance

```
Kali (attacker) ──► Ubuntu / Metasploitable2 / Windows (targets)
                         │
                         └──► Wazuh SIEM on Ubuntu (watches it all)
```

**Mac vs Windows in one line:** on a Mac (ARM) everything is native ARM64 except Metasploitable2, which must be emulated. On a Windows PC (x86) all four use prebuilt Intel images directly — no emulation.
