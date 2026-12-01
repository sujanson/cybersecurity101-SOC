# 30-Day SOC Sprint (Oslo) — 30 Nov to 29 Dec 2026

This is the detailed December execution plan. It's the hands-on version of **Phase 1 and Phase 2** in [`ROADMAP.md`](ROADMAP.md): the roadmap is the long arc to a job, this sprint is what I actually do this month. About 80% lab work, 2 hours a day next to my course.

## Outcome after 30 days

By 29 December I will have:

- A home SOC lab on GitHub (sujanson): Wazuh SIEM, Sysmon and Suricata, with screenshots and a diagram
- 5 detection write-ups: run an attack from Kali, find it in Wazuh, write the rule, map it to MITRE ATT&CK
- 2 incident reports in SOC format (timeline, IOCs, impact, recommendation)
- At least 20 simulated SOC alerts triaged on LetsDefend
- A SOC-aimed CV, interview answers, and an application sent
- One certification exam booked for January (Security+ or SC-200) — passing one in 30 days isn't realistic, but booking it gives me a date to aim at

## The two target roles

Both are part-time Oslo SOC roles with shift work — the usual first step into security in Norway.

> ⚠️ **Verify these before relying on them** — postings get pulled and deadlines move. Open the live posting and confirm.

| | DeepOcean: Junior Security Analyst | mnemonic: SOC Trainee |
| --- | --- | --- |
| Deadline | 20.12.2026 | 02.11.2026 (closed; they hire yearly) |
| Type | Permanent, part-time, 10 positions | Part-time while studying, hybrid |
| Location | Munkedamsveien 45, Oslo; no home office | Oslo, MDR Cyber Defence Centre |
| Daily work | IT security analysis in a SOC | Incidents at network/cloud/host level; EDR; system health |
| Hours | Not stated | Mostly evenings, nights, weekends |
| Language | Not stated; ask the SOC manager | Fluent Norwegian **and** English |
| Clearance | Not stated | Must be able to get Norwegian clearance |

**What both want vs where I am:**

| Skill they want | Me today | Covered in |
| --- | --- | --- |
| Log analysis in a SIEM | First Wazuh setup done | Weeks 1–2 |
| Host analysis (Windows/Linux) | Basic | Week 1: Sysmon + Event IDs |
| Network analysis | Good basics, nmap | Week 2: Suricata; Week 3: Wireshark |
| EDR and incident handling | New | Week 3: triage + reports |
| Threat intelligence | New | Week 3: IOC lookups |
| Analytical mindset | Developer + robotics background | My write-ups are the proof |
| Norwegian | Learning bokmål | Daily SOC vocabulary |

My developer background is an advantage — SOC teams want analysts who can script and automate. My robotics work touches OT (industrial) security, which matters to DeepOcean (subsea), Statkraft and DNV. Both go on the CV.

## Lab setup

Keep the lab I have and add one role per VM. Ubuntu runs Wazuh **and** acts as the Linux target to save RAM.

- **Memory:** Wazuh ~4 GB, Windows 4 GB, Kali 2 GB. On 8 GB of Mac RAM, run Kali plus one target at a time.
- **DVWA:** if it's on Kali, move it to Ubuntu (Docker) so Wazuh sees the web logs.
- **Snapshots:** UTM snapshot every VM before each attack, so I can roll back in seconds.

## Week 1 (30 Nov – 6 Dec): See everything in the SIEM

Goal: every important action on Windows and Ubuntu shows up in Wazuh, and I know which event to look for.

- [ ] **Day 1 — Windows logging.** Install Sysmon (SwiftOnSecurity config). Turn on PowerShell script-block logging. Make the Wazuh agent forward the Sysmon and PowerShell channels.
- [ ] **Day 2 — Event IDs by heart.** Trigger each and find it in Wazuh: 4624/4625, 4688, 4720, 4732, 7045, 1102, and Sysmon 1, 3, 11. One line per ID in a cheat sheet.
- [ ] **Day 3 — Linux side.** Ubuntu agent: find SSH logins, sudo use, new users. Add file integrity monitoring on /etc and a test folder; change a file, find the alert.
- [ ] **Day 4 — First custom rule.** In local_rules.xml, write a rule that fires on 5 failed logins in 2 minutes. Test with wrong passwords.
- [ ] **Day 5 — Dashboard.** Small Wazuh dashboard: failed logins, new users, top alerting agents, alerts by severity.
- [ ] **Days 6–7 — Ship it.** This repo: README, lab diagram, screenshots, Event ID cheat sheet. TryHackMe rooms: Windows Event Logs, Sysmon, Wazuh.

**Done when:** I can say which Event ID or log proves a given action, and show it live.

## Week 2 (7–13 Dec): Attack from Kali, catch it in Wazuh

Goal: five detections, each with the same template. This is the core of the portfolio.

**Write-up template (one page each):** what I did on Kali · what it looks like in the logs (screenshot) · the Wazuh rule that fired or that I wrote · MITRE ATT&CK technique ID · how a defender should respond.

- [ ] **Detection 1 — Port scan (T1046).** Install Suricata on Ubuntu, send eve.json to Wazuh. Scan with `nmap -sS` and `-A`, find the alerts.
- [ ] **Detection 2 — SSH brute force (T1110).** Hydra against SSH. Find alerts, turn on Wazuh active response to block the Kali IP, show the block working.
- [ ] **Detection 3 — Web attack (T1190).** SQL injection and XSS against DVWA (sqlmap, my Burp payloads). Find them in the Apache access log through Wazuh.
- [ ] **Detection 4 — Malicious PowerShell (T1059.001).** Run a harmless encoded PowerShell command (e.g. whoami). Find it in Sysmon event 1 and script-block logging.
- [ ] **Detection 5 — Persistence (T1136 + T1053).** Create a hidden local admin user and a scheduled task. Write a custom rule that alerts on both.
- [ ] **Extra:** Atomic Red Team on Windows, run 3 more tests, note which ones Wazuh did **not** catch. Finding gaps is what detection engineers do.

**Job task:** send the DeepOcean application (deadline 20.12.2026). First call or email the SOC manager about language and clearance — in Norway a short call like this is normal and gets you noticed.

**Done when:** 5 write-ups in the repo, each with an ATT&CK ID.

## Week 3 (14–20 Dec): Think like a shift analyst

Goal: take an alert from "something fired" to a written verdict.

- [ ] **Days 1–2 — Alert queue.** Free LetsDefend account, triage ≥20 alerts. For each: true or false positive + one line why.
- [ ] **Day 3 — Network evidence.** Capture a pcap with tcpdump while repeating Detections 1–3. In Wireshark, find the scan, the brute force and the SQLi by filter. Then one exercise from malware-traffic-analysis.net.
- [ ] **Day 4 — Threat intel.** Look up IPs, domains and hashes on VirusTotal, AbuseIPDB and AlienVault OTX. Learn to describe an IOC and your confidence in it.
- [ ] **Day 5 — KQL.** Many Norwegian firms run Microsoft Sentinel/Defender. In the free Log Analytics demo workspace write 5 queries: failed logins by user, rare processes, logons outside work hours, top source IPs, a join of two tables.
- [ ] **Days 6–7 — Blind incident.** Script that downloads a file, runs encoded PowerShell, creates a scheduled task and adds a user. Run it, wait a day, investigate in Wazuh cold. Write a full incident report. Write a second from a LetsDefend case.

**Done when:** 2 incident reports in the repo, and I can explain the first 15 minutes of an alert without notes.

## Week 4 (21–29 Dec): Package it and get ready for January

Goal: turn the lab into something I can show and apply with. Hiring in Norway slows around jul; new trainee/junior rounds open in January.

- [ ] **Polish the repo.** Clear README (what, why, architecture, 5 detections, 2 reports), one screenshot per detection, pinned links from GitHub profile and mrsojourn.online.
- [ ] **Record a 3-minute demo video:** attack from Kali → alert in Wazuh → triage. Link it in the CV.
- [ ] **Update CV with SOC keywords:** SIEM (Wazuh), Sysmon, Windows Event Logs, Suricata, MITRE ATT&CK, incident triage, KQL, Linux, networking, Python/scripting. A line on robotics/OT and one on the course.
- [ ] **Practise interview answers out loud:** steps after a phishing alert; true vs false positive; TCP handshake and common ports; 4625 and 4688; detecting lateral movement; why a SOC; night shifts.
- [ ] **Book one exam for Jan/Feb:** Security+ (widely recognised) or SC-200 (pick this if the postings I want mention Microsoft tools).
- [ ] **Applications:** job alerts on FINN, arbeidsplassen.nav.no, LinkedIn for "SOC", "sikkerhetsanalytiker", "junior security analyst". Shortlist: DeepOcean, mnemonic, Defendable, Netsecurity, Fence, Sopra Steria, Statkraft CSIRT, DNV Cyber Trainee 2027, Nordic Maritime Cyber Resilience Centre.
- [ ] **Post on LinkedIn** in English with a short Norwegian summary. Tag the course and my mentor.

## Daily rhythm

About 2 hours a day next to the course, lab before reading.

| Block | Time | What |
| --- | --- | --- |
| Warm-up | 15 min | One short TryHackMe or LetsDefend task |
| Lab | 75 min | Today's exercise |
| Write-up | 20 min | Screenshot and notes into this repo |
| Norwegian | 10 min | 5 SOC words a day |

**SOC words first:** hendelse (incident), varsel (alert), logg (log), trussel (threat), sårbarhet (vulnerability), angrep (attack), håndtering (handling), etterforskning (investigation), falsk positiv (false positive), vaktordning (on-call rota).

## Norwegian market notes

- Many SOC jobs need Norwegian; some (e.g. Statkraft CSIRT) accept Norwegian or English. "Learning Norwegian, B1 by summer" on the CV helps.
- Security clearance (sikkerhetsklarering) is common for public-sector / critical-infrastructure SOCs. The employer applies for it after hiring.
- Evening, night and weekend shifts are normal for juniors. Saying you're happy with them in an interview is a plus.
- Meet people: OWASP Oslo meetups and the Oslo security conferences are good places to talk to SOC managers face to face.
