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

## What I learned
