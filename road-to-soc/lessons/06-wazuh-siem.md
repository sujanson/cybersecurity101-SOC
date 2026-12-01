# Module 6: SIEM with Wazuh

**Goal:** stop reading logs one machine at a time. Collect everything, alert on it, triage like a SOC analyst.

## 6.1 Connect everything

- Agents on Windows 11, Kali and Ubuntu: `sudo systemctl status wazuh-agent` / `Get-Service WazuhSvc`
- Sysmon → Wazuh: add to `C:\Program Files (x86)\ossec-agent\ossec.conf`, then `Restart-Service WazuhSvc`

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

## 6.2 Rules to recognise

| Rule | Fires when |
| --- | --- |
| 5710 | SSH login with a non-existent user |
| 5712 | SSH brute force |
| 5715 | SSH login succeeded |
| 60122 | Windows logon failure |
| 60204 | Multiple Windows logon failures |
| 550 / 554 | File integrity: changed / added |

## 6.3 Triage routine

1. **What** fired, how serious?
2. **Who and where:** host, user, source IP
3. **Context:** before/after on that host; external IP → AbuseIPDB / VirusTotal
4. **Verdict:** true positive, false positive, benign
5. **Action:** close, escalate, contain + short ticket

## 6.4 Mini-projects

- [ ] Brute force → rule 5712 → triage (bonus: active response to block the IP)
- [ ] Recon detection: `nmap -sS -p- <target>`, what was visible and what wasn't
- [ ] Windows persistence: backdoor admin user + `schtasks /create /tn Updater /tr notepad.exe /sc onlogon`, map to MITRE T1136 / T1053

### My notes

_..._
