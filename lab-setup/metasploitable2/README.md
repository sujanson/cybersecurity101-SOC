# Metasploitable2 — vulnerable target

A deliberately insecure Linux box to attack. **This is the x86-only one** — no ARM build exists, so on Apple Silicon it runs under emulation at a performance penalty. Fine for a lab target.

## Links

| Link | What |
| --- | --- |
| https://sourceforge.net/projects/metasploitable/ | Official download (`.zip` with a VMware `.vmdk` disk) |
| https://docs.rapid7.com/metasploit/metasploitable-2/ | What's vulnerable on it (Rapid7 docs) |

## Why it's different

There's no ARM version of Metasploitable2 and no plans for one, so it can't run natively on Apple Silicon. In UTM you run it as an **Emulated** x86_64 VM — slower, but perfectly usable as a target.

## Install

1. Install qemu's tools on the Mac (for the disk convert):

   ```bash
   brew install qemu
   ```

2. Download and unzip from SourceForge, then convert the disk to UTM's format:

   ```bash
   cd ~/Downloads/Metasploitable2-Linux
   qemu-img convert -O qcow2 Metasploitable.vmdk Metasploitable.qcow2
   ```

3. In UTM: **Create → Emulate → Linux** (architecture x86_64), then replace its disk with the `Metasploitable.qcow2` you made.

## Settings

- Mode: **Emulate** (x86_64)
- RAM: 1–2 GB is plenty · expect it to feel slow — that's the emulation, not a mistake
- Default login: `msfadmin` / `msfadmin`

## Safety

- 🔒 **Never bridge this to your real network.** Keep it on a host-only / internal UTM network — it's full of holes by design. See [`../networking/`](../networking/).

> Hypervisor setup: [`../UTM/`](../UTM/)
