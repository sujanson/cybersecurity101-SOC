# Ubuntu Server — Wazuh SIEM + Linux target

Runs the Wazuh SIEM server (`sujanserver`) and doubles as the Linux target, which saves RAM.

## Links

| Link | What |
| --- | --- |
| https://ubuntu.com/download/server | Official download — choose the **ARM64** build (24.04 LTS) |
| https://mac.getutm.app/gallery/ | UTM gallery also has ready-made Ubuntu ARM images |
| https://documentation.ubuntu.com/server/ | Ubuntu Server docs |
| https://documentation.wazuh.com | Wazuh install + config docs |

## Install

1. In UTM: **Create → Virtualize → Linux**, point to the Ubuntu ARM64 ISO.
2. During install, enable **OpenSSH server** so you can SSH in.
3. Set the hostname to `sujanserver`.

## Settings

- Mode: **Virtualize** (native ARM64)
- RAM: ~4 GB (Wazuh is memory-hungry) · CPU: 2 cores · Disk: 40–60 GB

## Notes

- Wazuh install is covered in the lessons: [`../../road-to-soc/lessons/06-wazuh-siem.md`](../../road-to-soc/lessons/06-wazuh-siem.md) and the project [`../../cybersecurity-projects/05-wazuh-siem/`](../../cybersecurity-projects/05-wazuh-siem/).
- First thing after install: `sudo apt update && sudo apt full-upgrade`

> Hypervisor setup: [`../UTM/`](../UTM/)
