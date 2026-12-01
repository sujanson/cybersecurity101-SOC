<p align="center">
  <img src="assets/hero.svg" alt="sujanson — Cybersecurity, road to SOC analyst" width="100%">
</p>

# Cybersecurity Journey 🛡️

Hi, I'm **Sujan**, a developer based in Oslo working towards my first **SOC Analyst** role in 2027.

This repo is my learning log. Everything I practise in my home lab and in my cybersecurity class ends up here, so you can see what I've actually done, not just what I've read.

## What's inside

| Folder | What it is |
| --- | --- |
| [`lab-setup/`](lab-setup/) | How to build the lab on a MacBook: UTM, Kali, Ubuntu, Metasploitable2, Windows — download links and settings |
| [`road-to-soc/`](road-to-soc/) | My roadmap to an entry-level SOC job: Linux terminal and log lessons, exercises, cheat sheet, and incident write-ups |
| [`cybersecurity-projects/`](cybersecurity-projects/) | Hands-on projects from my cybersecurity class and home lab: recon, vulnerability scanning, exploitation, web app security, SIEM, digital forensics |
| [`TOOLKIT.md`](TOOLKIT.md) | 🧰 Quick reference I keep open: common ports, Event IDs, log paths, ATT&CK, one-liners, lookup tools |

## My home lab

All of this runs on a MacBook with UTM:

- **Kali Linux**: attacker machine (nmap, Nessus Essentials, Metasploit, Hydra, Burp Suite, sqlmap)
- **Ubuntu Server** (`sujanserver`): Wazuh SIEM server and log practice box
- **Metasploitable2**: intentionally vulnerable target
- **Windows 11**: endpoint with Event Logs, Sysmon and a Wazuh agent

## Background

I build web and mobile apps (React, Next.js, FastAPI, Python) and have a robotics background (drones, UR10e cobot, MiR100, Arduino, Raspberry Pi). I'm bringing that automation and problem-solving mindset into security operations.

> ⚠️ Everything here was done in my own isolated lab against machines I own. Don't run these techniques against systems you don't have permission to test.
