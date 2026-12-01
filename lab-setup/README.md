# Lab setup (MacBook / Apple Silicon)

Everything needed to build the lab, one folder per piece. This is for a **MacBook with Apple Silicon (M1/M2/M3)**, which is ARM64 — so you want ARM64 images, not Intel/x86.

> **The one big gotcha:** Apple Silicon is ARM. Most Linux images run great as ARM64. **Metasploitable2 is x86 only** and has to be *emulated*, which is slow — see its folder.

## Folders

| Folder | What it covers |
| --- | --- |
| [`UTM/`](UTM/) | The hypervisor that runs all the VMs — download + how Virtualize vs Emulate works |
| [`kali/`](kali/) | Attacker machine — ARM64 image links and settings |
| [`ubuntu/`](ubuntu/) | Wazuh server + Linux target — ARM64 download and settings |
| [`metasploitable2/`](metasploitable2/) | Vulnerable target (the x86 emulation one) |
| [`windows/`](windows/) | Windows 11 ARM endpoint |
| [`networking/`](networking/) | Connecting the VMs safely + post-install checklist |

## The lab at a glance

```
Kali (attacker) ──► Ubuntu / Metasploitable2 / Windows (targets)
                         │
                         └──► Wazuh SIEM on Ubuntu (watches it all)
```

Build order: UTM first, then Kali and Ubuntu (both native ARM64 and quick), then Windows, then Metasploitable2 last (the slow one). Finish each with a snapshot — see [`networking/`](networking/).
