# 🧰 SOC Analyst Toolkit — quick reference

The stuff I always need but never remember. Ctrl+F this file.

- [Common ports](#common-ports)
- [Windows Event IDs](#windows-event-ids)
- [Linux log locations](#linux-log-locations)
- [MITRE ATT&CK tactics](#mitre-attck-tactics-the-order-of-an-attack)
- [First 15 minutes of an alert](#first-15-minutes-of-an-alert)
- [Handy command one-liners](#handy-command-one-liners)
- [nmap flags](#nmap-flags)
- [Online tools](#online-lookup-tools)
- [HTTP status codes](#http-status-codes)
- [Private IP ranges](#private-ip-ranges)

---

## Common ports

| Port | Service | Notes for a SOC analyst |
| --- | --- | --- |
| 20 / 21 | FTP | Cleartext; creds sniffable |
| 22 | SSH | Brute-force target; watch failed logins |
| 23 | Telnet | Cleartext, should never be open |
| 25 | SMTP | Mail sending; spam/exfil |
| 53 | DNS | Tunnelling / C2 hides here |
| 67 / 68 | DHCP | |
| 80 | HTTP | Web attacks in access logs |
| 88 | Kerberos | AD auth; kerberoasting |
| 110 | POP3 | Mail retrieval, cleartext |
| 135 / 139 | RPC / NetBIOS | Windows, lateral movement |
| 143 | IMAP | Mail retrieval |
| 161 / 162 | SNMP | Device info leak |
| 389 | LDAP | AD directory queries |
| 443 | HTTPS | Encrypted web; most traffic/C2 |
| 445 | SMB | File shares; ransomware & lateral movement (EternalBlue) |
| 514 | Syslog | Log forwarding |
| 587 | SMTP (submission) | Authenticated mail |
| 636 | LDAPS | Encrypted LDAP |
| 1433 / 1434 | MSSQL | Database |
| 1521 | Oracle DB | Database |
| 3306 | MySQL | Database |
| 3389 | RDP | Remote Desktop; huge brute-force & ransomware target |
| 5432 | PostgreSQL | Database |
| 5900 | VNC | Remote desktop, often weak passwords |
| 5985 / 5986 | WinRM | Remote PowerShell; lateral movement |
| 6379 | Redis | Often exposed, unauthenticated |
| 8080 / 8443 | HTTP(S) alt | Proxies, web apps, admin panels |
| 9200 | Elasticsearch | Data exposure |

**Rule of thumb:** cleartext (21, 23, 80, 110) = creds and data visible in a pcap. RDP (3389) and SMB (445) open to the internet = top ransomware entry points.

## Windows Event IDs

| ID | Log | Meaning |
| --- | --- | --- |
| 4624 | Security | Logon success |
| 4625 | Security | Logon failure (many = brute force) |
| 4634 / 4647 | Security | Logoff |
| 4648 | Security | Logon with explicit credentials (runas) |
| 4672 | Security | Admin privileges at logon |
| 4688 | Security | New process created |
| 4689 | Security | Process exited |
| 4720 | Security | User account created |
| 4722 | Security | User account enabled |
| 4724 | Security | Password reset attempt |
| 4728 / 4732 / 4756 | Security | User added to a (global/local/universal) group |
| 4738 | Security | User account changed |
| 4740 | Security | Account locked out |
| 4768 / 4769 | Security | Kerberos TGT / service ticket requested |
| 1102 | Security | Audit log cleared ⚠️ |
| 7045 | System | New service installed |
| 7030 / 7040 | System | Service errors / start-type changed |
| 4104 | PowerShell/Operational | Script block logging |
| 4103 | PowerShell/Operational | Module/pipeline logging |

**Logon Types (in 4624/4625):** 2 = interactive (keyboard) · 3 = network (SMB/share) · 4 = batch · 5 = service · 7 = unlock · 8 = cleartext network · 9 = new credentials · 10 = RemoteInteractive (RDP) · 11 = cached.

**Sysmon:** 1 = process created (full command line) · 2 = file creation time changed · 3 = network connection · 7 = image loaded (DLL) · 8 = remote thread (injection) · 11 = file created · 13 = registry value set · 22 = DNS query.

## Linux log locations

| Path | What |
| --- | --- |
| /var/log/auth.log | Logins, SSH, sudo, user changes (Debian/Ubuntu) |
| /var/log/secure | Same, on RHEL/CentOS |
| /var/log/syslog | General system messages |
| /var/log/messages | General messages (RHEL) |
| /var/log/kern.log | Kernel / firewall |
| /var/log/faillog, `lastb` | Failed logins |
| /var/log/apt/history.log | Package installs |
| /var/log/apache2/ , /var/log/nginx/ | Web access + error logs |
| /var/log/ufw.log | Firewall |
| `journalctl` | systemd journal (Kali and modern distros) |
| ~/.bash_history | Shell commands run by a user |

## MITRE ATT&CK tactics (the order of an attack)

1. **Reconnaissance** — researching the target (T1595 scanning)
2. **Resource Development** — building infrastructure
3. **Initial Access** — getting in (T1190 web exploit, T1566 phishing)
4. **Execution** — running code (T1059 scripting)
5. **Persistence** — staying in (T1136 new account, T1053 scheduled task)
6. **Privilege Escalation** — getting admin
7. **Defense Evasion** — hiding (T1070 clearing logs)
8. **Credential Access** — stealing passwords (T1110 brute force)
9. **Discovery** — looking around (T1046 network service discovery)
10. **Lateral Movement** — spreading (T1021 remote services)
11. **Collection** — gathering data
12. **Command and Control** — remote control (T1071)
13. **Exfiltration** — stealing data out
14. **Impact** — damage (T1486 ransomware)

Look up any technique at [attack.mitre.org](https://attack.mitre.org).

## First 15 minutes of an alert

1. **What fired?** Rule name, severity, time.
2. **Who / where?** Host, user, source IP. Internal or external IP?
3. **Is it real?** Does the behaviour match a known-good activity (patching, admin, backup)?
4. **Scope.** One host or many? First time or recurring?
5. **Enrich.** Check the IP/domain/hash on VirusTotal + AbuseIPDB.
6. **Verdict.** True positive / false positive / benign.
7. **Act.** Close with a note, escalate to Tier 2, or contain (block IP, isolate host, disable user).
8. **Write it down.** Every step, with timestamps — that's the ticket.

## Handy command one-liners

```bash
# Top source IPs in failed SSH logins
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head

# Usernames attackers tried
grep "Failed password" /var/log/auth.log | grep -oP 'for (invalid user )?\K\S+' | sort | uniq -c | sort -nr

# Did anyone actually log in?
grep "Accepted" /var/log/auth.log

# What's listening, and which program owns it
sudo ss -tulpn

# Live tail with a filter
tail -f /var/log/auth.log | grep --line-buffered "Failed"

# Count matches across a folder
grep -rc "error" /var/log 2>/dev/null | grep -v ':0'

# Processes by memory then CPU
ps aux --sort=-%mem | head
```

```powershell
# Failed logons, last 20
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20 | Format-Table TimeCreated, Message -Wrap

# New processes (needs 4688 auditing on)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4688} -MaxEvents 20

# Count failed logons
(Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -ErrorAction SilentlyContinue).Count

# Listening ports + owning process
Get-NetTCPConnection -State Listen | Select LocalPort, OwningProcess
```

## nmap flags

| Flag | Does |
| --- | --- |
| `-sn` | Ping sweep — which hosts are up |
| `-sS` | SYN (stealth) scan |
| `-sT` | Full TCP connect scan |
| `-sU` | UDP scan |
| `-sV` | Service + version detection |
| `-O` | OS detection |
| `-sC` | Default scripts |
| `-A` | Aggressive: -sV -O -sC + traceroute |
| `-p-` | All 65535 ports |
| `-p 80,443` | Specific ports |
| `-T0`–`-T5` | Timing: 0 slow/stealthy, 4 fast, 5 insane |
| `-oN file` | Save normal output |
| `-Pn` | Skip host discovery (assume up) |

## Online lookup tools

| Tool | For |
| --- | --- |
| [VirusTotal](https://www.virustotal.com) | Files, hashes, URLs, IPs against 70+ engines |
| [AbuseIPDB](https://www.abuseipdb.com) | Is this IP a known abuser? |
| [AlienVault OTX](https://otx.alienvault.com) | Threat intel, IOCs |
| [URLScan.io](https://urlscan.io) | Safely inspect a URL |
| [Any.run](https://any.run) | Interactive malware sandbox |
| [Hybrid Analysis](https://www.hybrid-analysis.com) | Malware sandbox |
| [CyberChef](https://gchq.github.io/CyberChef) | Decode/encode (base64, hex, URL) — "the cyber swiss army knife" |
| [MITRE ATT&CK](https://attack.mitre.org) | Technique lookup |
| [GTFOBins](https://gtfobins.github.io) | Linux binaries abused for privesc |
| [LOLBAS](https://lolbas-project.github.io) | Windows binaries abused by attackers |
| [Shodan](https://www.shodan.io) | What's exposed on an IP/domain |
| [MXToolbox](https://mxtoolbox.com) | Email headers, blacklists, DNS |

## HTTP status codes

| Code | Meaning | In logs |
| --- | --- | --- |
| 200 | OK | Normal |
| 301 / 302 | Redirect | |
| 401 | Unauthorized | Auth needed |
| 403 | Forbidden | Access denied — scanning probes |
| 404 | Not found | Lots in a row = directory brute force |
| 500 | Server error | App broke — maybe injection |
| 503 | Unavailable | Overload / DoS |

## Private IP ranges

Traffic within these is internal (RFC 1918):

- `10.0.0.0/8` (10.0.0.0 – 10.255.255.255)
- `172.16.0.0/12` (172.16.0.0 – 172.31.255.255)
- `192.168.0.0/16` (192.168.0.0 – 192.168.255.255)
- `127.0.0.0/8` = loopback (localhost) · `169.254.0.0/16` = APIPA (no DHCP)

**My UTM lab** usually sits in `192.168.64.0/24`. An external (public) IP in a log means traffic left or entered the network — worth more attention than internal-to-internal.
