# Lab setup on a MacBook (Apple Silicon)

All four VMs on an Apple Silicon Mac (M1/M2/M3). Apple Silicon is **ARM64**, so use ARM64 images — not Intel/x86.

**The one big gotcha:** most Linux runs great as ARM64, but **Metasploitable2 is x86 only** and must be *emulated* (slow). Everything else is native and fast.

Build order: UTM → Kali → Ubuntu → Windows → Metasploitable2 (last, it's the slow one). Snapshot each VM when it's clean.

---

## UTM (the hypervisor)

The free app that runs all the VMs.

| Link | What |
| --- | --- |
| https://mac.getutm.app | Download (free `.dmg`) |
| https://mac.getutm.app/gallery/ | Prebuilt VM gallery |
| https://docs.getutm.app | Documentation |

**Install:** download the `.dmg`, drag UTM into Applications, open it. (The App Store version is the same app for ~$10, only adds auto-updates.)

**The setting that matters — Virtualize vs Emulate:**

- **Virtualize** = near-native speed, for ARM64 guests (Kali, Ubuntu, Windows 11 ARM)
- **Emulate** = run a different CPU (x86) slowly — only for Metasploitable2

---

## Kali Linux (attacker)

nmap, Hydra, Metasploit, Burp Suite, sqlmap.

| Link | What |
| --- | --- |
| https://www.kali.org/get-kali | Downloads — pick the **Apple Silicon (ARM64)** tab |
| https://www.kali.org/get-kali/#kali-virtual-machines | Prebuilt UTM image (easiest) |
| https://www.kali.org/get-kali/#kali-installer-images | ARM64 installer ISO (more control) |

- Mode: **Virtualize** · RAM: 2–4 GB · CPU: 2–4 cores · Disk: 40 GB+
- Prebuilt image login: `kali` / `kali`
- ⚠️ Use the **ARM64** image. The x86/amd64 one will **not boot** on Apple Silicon.

---

## Ubuntu Server (Wazuh SIEM + Linux target)

Runs Wazuh (`sujanserver`) and doubles as the Linux target.

| Link | What |
| --- | --- |
| https://ubuntu.com/download/server | Download — choose the **ARM64** build (24.04 LTS) |
| https://mac.getutm.app/gallery/ | UTM gallery also has Ubuntu ARM images |
| https://documentation.wazuh.com | Wazuh install docs |

- Mode: **Virtualize** · RAM: ~4 GB (Wazuh is memory-hungry) · CPU: 2 cores · Disk: 40–60 GB
- During install: enable **OpenSSH server**, hostname `sujanserver`
- Wazuh install: see [`../../road-to-soc/lessons/06-wazuh-siem.md`](../../road-to-soc/lessons/06-wazuh-siem.md)

---

## Windows 11 (endpoint)

Where you practise Event Logs, Sysmon and the Wazuh agent.

| Link | What |
| --- | --- |
| https://docs.getutm.app/guides/windows/ | UTM's Windows 11 ARM guide (image + guest tools) |
| https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon | Sysmon download |
| https://github.com/SwiftOnSecurity/sysmon-config | Sysmon config to use |

- Mode: **Virtualize** (Windows 11 ARM runs near-native on Apple Silicon)
- RAM: 4 GB · CPU: 2–4 cores · Disk: 64 GB
- After install, set up logging: see [`../../road-to-soc/lessons/05-windows-logs.md`](../../road-to-soc/lessons/05-windows-logs.md)

---

## Metasploitable2 (vulnerable target — the x86 one)

No ARM build exists, so on Apple Silicon it runs **emulated** at a performance penalty. Fine as a target.

| Link | What |
| --- | --- |
| https://sourceforge.net/projects/metasploitable/ | Download (`.zip` with a VMware `.vmdk`) |
| https://docs.rapid7.com/metasploit/metasploitable-2/ | What's vulnerable on it |

**Install:**

1. Install qemu's tools on the Mac: `brew install qemu`
2. Unzip the download, then convert the disk:

   ```bash
   cd ~/Downloads/Metasploitable2-Linux
   qemu-img convert -O qcow2 Metasploitable.vmdk Metasploitable.qcow2
   ```

3. In UTM: **Create → Emulate → Linux** (x86_64), then replace its disk with `Metasploitable.qcow2`.

- Mode: **Emulate** · RAM: 1–2 GB · login: `msfadmin` / `msfadmin`
- Expect it to feel slow — that's the emulation, not a mistake.
- 🔒 Keep it on a **host-only** network (below). It's full of holes by design.

---

## Networking (so attacks work but stay contained)

| Mode | Does | Use for |
| --- | --- | --- |
| **Shared Network** | VMs reach each other + internet via the Mac | Installing, updating, downloading tools |
| **Host Only** | VMs reach each other + Mac, **not** the internet/home LAN | Once you start attacking targets |
| **Bridged** | VM gets an IP on your real home LAN | ⚠️ avoid for targets |

Find a VM's IP: `ip a` (Linux) / `ipconfig` (Windows). The lab usually sits in `192.168.64.0/24`. Record IPs and logins in [`../../TOOLKIT.md`](../../TOOLKIT.md).

## After every install

- [ ] **UTM snapshot** of the clean VM (roll back after attacks)
- [ ] `sudo apt update && sudo apt full-upgrade` on Kali and Ubuntu
- [ ] Record the VM's IP and login
- [ ] Confirm Kali can `ping` each target
