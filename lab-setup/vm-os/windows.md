# Lab setup on a Windows PC (Intel/AMD)

All four VMs on a normal Windows PC. A Windows PC is **x86_64**, which is the architecture every security VM is built for — so this is the easy path: prebuilt Intel images, **no ARM, no emulation**.

Build order: hypervisor → Kali → Ubuntu → Metasploitable2 → Windows target. Snapshot each VM when it's clean.

---

## Hypervisor (pick one)

| Link | What |
| --- | --- |
| https://www.virtualbox.org/wiki/Downloads | **VirtualBox** — free, open source, easiest |
| https://www.vmware.com/products/workstation-pro.html | **VMware Workstation Pro** — free for personal use, more polished |

Either works. VirtualBox is the common choice for a free lab. Install it, then import/boot the images below.

---

## Kali Linux (attacker)

| Link | What |
| --- | --- |
| https://www.kali.org/get-kali | Downloads |
| https://www.kali.org/get-kali/#kali-virtual-machines | **Prebuilt VirtualBox / VMware image** (64-bit) — easiest |
| https://www.kali.org/get-kali/#kali-installer-images | 64-bit installer ISO (more control) |

- Use the **64-bit (amd64)** image — not ARM.
- Prebuilt image: just import the `.ova` (VirtualBox) or open the `.vmx` (VMware). Login `kali` / `kali`.
- RAM: 2–4 GB · CPU: 2–4 cores · Disk: 40 GB+

---

## Ubuntu Server (Wazuh SIEM + Linux target)

| Link | What |
| --- | --- |
| https://ubuntu.com/download/server | Download — **64-bit (amd64)** build, 24.04 LTS |
| https://documentation.wazuh.com | Wazuh install docs |

- New VM → attach the Ubuntu ISO → install.
- During install: enable **OpenSSH server**, hostname `sujanserver`.
- RAM: ~4 GB · CPU: 2 cores · Disk: 40–60 GB

---

## Metasploitable2 (vulnerable target)

On a Windows PC this just works — it's a native x86 image, no conversion needed.

| Link | What |
| --- | --- |
| https://sourceforge.net/projects/metasploitable/ | Download (`.zip` with a VMware `.vmdk`) |
| https://docs.rapid7.com/metasploit/metasploitable-2/ | What's vulnerable on it |

- **VMware:** unzip, open the `.vmx` directly.
- **VirtualBox:** create a new Linux VM, and instead of a new disk, **use the existing `.vmdk`** from the zip.
- RAM: 512 MB–1 GB · login: `msfadmin` / `msfadmin`
- 🔒 Set its network to **Host-only** (below). It's full of holes by design.

---

## Windows target (optional second Windows)

You're already on Windows, but for a clean isolated endpoint to attack and monitor, run a Windows VM:

| Link | What |
| --- | --- |
| https://www.microsoft.com/software-download/windows11 | Windows 11 ISO (or an eval image) |
| https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon | Sysmon |
| https://github.com/SwiftOnSecurity/sysmon-config | Sysmon config |

- RAM: 4 GB · CPU: 2–4 cores · Disk: 64 GB
- After install, set up logging: see [`../../road-to-soc/lessons/05-windows-logs.md`](../../road-to-soc/lessons/05-windows-logs.md)

---

## Networking (so attacks work but stay contained)

| VirtualBox mode | Does | Use for |
| --- | --- | --- |
| **NAT** | VM reaches the internet, isolated from other VMs | Updates, downloads |
| **Host-only** / **Internal** | VMs reach each other, not the internet/home LAN | Once you start attacking targets |
| **Bridged** | VM gets an IP on your real home LAN | ⚠️ avoid for targets |

Tip: give each VM **two adapters** — one NAT (for updates) and one Host-only (so Kali and the targets can reach each other safely).

Find a VM's IP: `ip a` (Linux) / `ipconfig` (Windows). Record IPs and logins in [`../../TOOLKIT.md`](../../TOOLKIT.md).

## After every install

- [ ] **Snapshot** the clean VM (roll back after attacks)
- [ ] `sudo apt update && sudo apt full-upgrade` on Kali and Ubuntu
- [ ] Record the VM's IP and login
- [ ] Confirm Kali can `ping` each target
