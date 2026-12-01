# 00 · Lab setup (MacBook / Apple Silicon)

Download links and basic settings for the whole lab. This is for a **MacBook with Apple Silicon (M1/M2/M3)**, which is ARM64 — so you want ARM64 images, not Intel/x86. Windows notes are at the bottom for reference.

> **The one big gotcha:** Apple Silicon is ARM. Most Linux images run great as ARM64. **Metasploitable2 is x86 only** and has to be *emulated*, which is slow — see its section below.

## 1. UTM (the hypervisor)

UTM is the free, open-source tool that runs the VMs.

- **Download:** https://mac.getutm.app → click Download, open the `.dmg`, drag UTM to Applications.
- The App Store version is the same app but costs about $10 — the only difference is automatic updates. The website download is free.
- In UTM, **Virtualize** = native ARM64 speed (use for Kali, Ubuntu, Windows ARM). **Emulate** = run a different CPU (x86) slowly — only needed for Metasploitable2.

## 2. Kali Linux (attacker)

Two options from the official page — https://www.kali.org/get-kali — pick the **Apple Silicon (ARM64)** tab:

| Option | What it is | When |
| --- | --- | --- |
| **Prebuilt UTM image** (under "Virtual Machines") | A ready-to-run `.utm` package, already configured | Easiest — recommended |
| **Installer ISO** (ARM64, under "Installer Images") | You install it yourself in a new UTM VM | More control over disk size and tools |

- Default login for the prebuilt image: `kali` / `kali`.
- Settings: 2–4 GB RAM, 2–4 cores, 40 GB+ disk.
- ⚠️ Do **not** grab the 64-bit (x86/amd64) image by mistake — it won't boot on Apple Silicon.

## 3. Ubuntu Server (Wazuh + Linux target)

- **Download:** https://ubuntu.com/download/server → choose the **ARM64** build (Ubuntu Server 24.04 LTS).
  - Apple Silicon can also use Ubuntu's prebuilt ARM image, or UTM's own gallery (https://mac.getutm.app/gallery/).
- In UTM: Create → Virtualize → Linux → point to the ISO.
- Settings: ~4 GB RAM (Wazuh is memory-hungry), 2 cores, 40–60 GB disk.
- During install: enable **OpenSSH server** so you can SSH in, and pick a hostname like `sujanserver`.

## 4. Metasploitable2 (vulnerable target)

**This is the x86-only one.** There's no ARM build and no plans for one, so on Apple Silicon it runs under emulation at a performance penalty — fine for a lab target.

- **Download:** https://sourceforge.net/projects/metasploitable/ → the `.zip` (it contains a VMware `.vmdk` disk).
- Convert the disk to UTM's format, then attach it to an **Emulated** (x86_64) Linux VM in UTM:

```bash
cd ~/Downloads/Metasploitable2-Linux
qemu-img convert -O qcow2 Metasploitable.vmdk Metasploitable.qcow2
# qemu-img comes from: brew install qemu
```

- In UTM: Create → **Emulate** → Linux (architecture x86_64) → then replace its disk with the `Metasploitable.qcow2` you made.
- Default login: `msfadmin` / `msfadmin`.
- Settings: 1–2 GB RAM is plenty. Expect it to feel slow — that's the emulation, not a mistake.
- 🔒 **Never bridge this to your real network.** Keep it on a host-only / internal UTM network — it's deliberately full of holes.

## 5. Windows 11 (endpoint)

- UTM can run **Windows 11 for ARM** virtualized at near-native speed on Apple Silicon.
- Easiest path: UTM's gallery guide at https://docs.getutm.app/guides/windows/ walks through downloading the Windows 11 ARM image and the SPICE guest tools.
- Settings: 4 GB RAM, 2–4 cores, 64 GB disk.
- After install, set up logging as in [`road-to-soc/lessons/05-windows-logs.md`](../../road-to-soc/lessons/05-windows-logs.md): Sysmon, PowerShell logging, and the Wazuh agent.

## Networking (so attacks work but stay contained)

- Give the VMs a shared network so Kali can reach the targets. In UTM, **Emulated VLAN / Shared Network** lets the VMs talk to each other and reach the internet through your Mac.
- For a fully isolated setup (recommended once you start real attacks), use a **Host Only** network so nothing leaks to your home LAN.
- Find each VM's IP with `ip a` (Linux) or `ipconfig` (Windows). Note them in [`TOOLKIT.md`](../../TOOLKIT.md).

## After every install

- [ ] Take a **UTM snapshot** of each VM once it's clean and configured, so you can roll back after an attack.
- [ ] Run updates: `sudo apt update && sudo apt full-upgrade` (Kali/Ubuntu).
- [ ] Record the VM's IP and login in your notes.

## Windows host note

If you ever do this on a Windows PC instead of the Mac: use **VirtualBox** (free) or **VMware Workstation**, and because a Windows PC is x86, you can use the **prebuilt Intel VM images** for Kali and Metasploitable2 directly — no ARM images, no emulation needed.
