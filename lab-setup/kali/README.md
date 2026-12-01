# Kali Linux — the attacker

The machine I run attacks from: nmap, Hydra, Metasploit, Burp Suite, sqlmap.

## Links

| Link | What |
| --- | --- |
| https://www.kali.org/get-kali | Official downloads — pick the **Apple Silicon (ARM64)** tab |
| https://www.kali.org/get-kali/#kali-virtual-machines | Prebuilt UTM image (easiest) |
| https://www.kali.org/get-kali/#kali-installer-images | ARM64 installer ISO (more control) |
| https://www.kali.org/docs/ | Kali documentation |

## Two ways to get it

| Option | What it is | When |
| --- | --- | --- |
| **Prebuilt UTM image** | Ready-to-run `.utm` package, already configured | Easiest — recommended |
| **Installer ISO** (ARM64) | You install it in a new UTM VM | More control over disk size and tools |

## Settings

- Mode: **Virtualize** (it's native ARM64)
- RAM: 2–4 GB · CPU: 2–4 cores · Disk: 40 GB+
- Default login for the prebuilt image: `kali` / `kali`

## Watch out

- ⚠️ Download the **Apple Silicon (ARM64)** image. The 64-bit (x86/amd64) one will **not boot** on an M1/M2/M3 Mac.
- First thing after install: `sudo apt update && sudo apt full-upgrade`

> Hypervisor setup: [`../UTM/`](../UTM/)
