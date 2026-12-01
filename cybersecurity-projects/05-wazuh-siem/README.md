# 05 · Wazuh SIEM setup

**Source:** home lab (Nov 2026) · **Tools:** Wazuh on Ubuntu Server (`sujanserver`)

## Goal

Run my own SIEM so every attack I do in the lab can also be seen from the defender's side.

## Architecture

```
Kali (agent) ─┐
Windows 11 (agent + Sysmon) ─┼──► Wazuh server on sujanserver (Ubuntu) ──► Dashboard / alerts
Ubuntu (agent) ─┘
```

## Steps

- [x] Install Wazuh server on Ubuntu VM
- [ ] Deploy agents: Windows 11, Kali, Ubuntu
- [ ] Forward Sysmon logs from Windows
- [ ] Trigger and triage first alerts (SSH brute force, Windows logon failures)

_Add install notes, problems I hit and how I fixed them, and dashboard screenshots._

## Week-2 detections to build

The five detections from the [30-day sprint](../../road-to-soc/30-day-sprint.md). Each becomes a one-page write-up (attack → logs → rule → ATT&CK → response).

| # | Detection | MITRE ATT&CK | Related project | Done |
| --- | --- | --- | --- | --- |
| 1 | Port scan | T1046 | [01-nmap-recon](../01-nmap-recon/) | ⬜ |
| 2 | SSH brute force | T1110 | — (Hydra → Ubuntu) | ⬜ |
| 3 | Web attack (SQLi + XSS) | T1190 | [04-dvwa-web-security](../04-dvwa-web-security/) | ⬜ |
| 4 | Malicious PowerShell | T1059.001 | — (Windows) | ⬜ |
| 5 | Persistence (user + task) | T1136 + T1053 | — (Windows) | ⬜ |

## What I learned
