# 01 · Network recon with nmap

**Source:** home lab · **Tools:** nmap on Kali · **Targets:** Metasploitable2, Ubuntu
**MITRE ATT&CK:** T1046 (Network Service Discovery) · **Sprint detection 1**

## Goal

Learn nmap from the basics: find live hosts, open ports and the services behind them.

## Commands I practise

```bash
nmap -sn 192.168.64.0/24          # which hosts are up (ping sweep)
nmap <target>                     # top 1000 TCP ports
nmap -p- <target>                 # all 65535 ports
nmap -sV <target>                 # service versions
nmap -sC -sV <target>             # default scripts + versions
nmap -O <target>                  # OS detection (needs sudo)
nmap -sS -p- -T4 <target> -oN scan.txt   # SYN scan, save output
```

## Findings

_Add the open ports and services found on Metasploitable2 here._

## Blue-team view

What does a scan look like from the defender's side? See the recon-detection mini-project in [`road-to-soc/lessons/06-wazuh-siem.md`](../../road-to-soc/lessons/06-wazuh-siem.md).

## What I learned
