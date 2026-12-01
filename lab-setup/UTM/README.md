# UTM — the hypervisor

UTM is the free, open-source app that runs all the VMs on the Mac.

## Links

| Link | What |
| --- | --- |
| https://mac.getutm.app | Download (free `.dmg`) |
| https://mac.getutm.app/gallery/ | Prebuilt VM gallery (ready-made Linux images) |
| https://docs.getutm.app | Official documentation and guides |
| App Store (search "UTM") | Same app, ~$10, only difference is automatic updates |

## Install

1. Go to https://mac.getutm.app → **Download**.
2. Open the `.dmg`, drag **UTM** into Applications.
3. Open it from Applications.

## The one setting that matters: Virtualize vs Emulate

| Mode | Speed | Use for |
| --- | --- | --- |
| **Virtualize** | Near-native | ARM64 guests: Kali, Ubuntu, Windows 11 ARM |
| **Emulate** | Slow | A different CPU (x86) on ARM: Metasploitable2 only |

On Apple Silicon, always Virtualize unless the image is x86-only. Emulation works but runs a fraction of native speed.

> Related: [`../kali/`](../kali/) · [`../ubuntu/`](../ubuntu/) · [`../windows/`](../windows/) · [`../metasploitable2/`](../metasploitable2/)
