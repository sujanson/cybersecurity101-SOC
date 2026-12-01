# 06 · Digital forensics: network, memory and disk

**Date:** Nov–Dec 2026 · **Source:** cybersecurity class · **Tools:** Wireshark, HxD, VirusTotal, FTK Imager, Volatility 3, Autopsy
**MITRE ATT&CK:** T1105 (Ingress Tool Transfer) · T1204.002 (User Execution: Malicious File)

## Goal

Learn the three main evidence sources a SOC analyst or incident responder works with: **network traffic**, **RAM** and **disk**. For each one: how to collect it without changing it, and how to find what actually happened.

## Quick guides (one A4 page each)

I made a printable cheat sheet for each part of the class so I can follow the lab again without the recording. Every link inside the PDFs is clickable: download the PDF (or open it in your browser) to use them.

| Guide | What it covers |
| --- | --- |
| 📄 [Network forensics with Wireshark](wireshark_network_forensics_quick_guide.pdf) | Finding a malware download in a pcap, extracting the file, checking it with HxD and VirusTotal |
| 📄 [Memory forensics with Volatility 3](volatility3_memory_forensics_quick_guide.pdf) | Capturing RAM with FTK Imager, installing Volatility 3, process / handle / network plugins |
| 📄 [Disk forensics with Autopsy](autopsy_disk_forensics_quick_guide.pdf) | Write-blocking and imaging a USB drive, building a case in Autopsy, recovering deleted files, reporting |

The editable HTML sources are in [`source/`](source/). Print them from Chrome as A4 with no margins to rebuild the PDFs.

## Setup

| What | Link |
| --- | --- |
| Wireshark | [wireshark.org/download](https://www.wireshark.org/download.html) |
| Lab capture | [NetsecExplained/Advanced-Wireshark-Network-Forensics](https://github.com/NetsecExplained/Advanced-Wireshark-Network-Forensics) → [`Scenario 1.pcapng`](https://github.com/NetsecExplained/Advanced-Wireshark-Network-Forensics/raw/master/Scenario%201.pcapng) |
| HxD hex editor | [mh-nexus.de/en/hxd](https://mh-nexus.de/en/hxd/) |
| VirusTotal | [virustotal.com](https://www.virustotal.com/) |
| FTK Imager 3.1.2 | Class mirror: [software.informer](https://accessdata-ftk-imager.software.informer.com/download/) (official source: Exterro) |
| Volatility 3 | [Releases](https://github.com/volatilityfoundation/volatility3/releases) · [Docs](https://volatility3.readthedocs.io/) |
| Autopsy | [autopsy.com/download](https://www.autopsy.com/download/) |
| Incident response reference | [NIST SP 800-61](https://csrc.nist.gov/pubs/sp/800/61/r3/final) (class shared [r2](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r2.pdf)) |

## Steps and findings

### 1. Network: who downloaded what?

Opened `Scenario 1.pcapng` and narrowed it down to the suspect host:

```text
ip.addr == 12.183.1.55
ip.addr == 12.183.1.55 && http.request
```

The interesting line:

```text
1111  12.183.1.55 → 46.161.20.66  HTTP  puskovayaustanovka.ru  GET /pusk.exe HTTP/1.1
```

An internal machine pulled an `.exe` over plain HTTP from a `.ru` domain. Exported it with **File → Export Objects → HTTP**.

### 2. Verify the file

- The hex view starts with `4D 5A` ("MZ"), so it's a Windows executable.
- VirusTotal threat categories: **trojan · fakeav · downloader**. It's a fake antivirus that pulls down more malware.

### 3. Memory

Captured RAM with FTK Imager (**File → Capture Memory**) and ran Volatility 3 plugins: `windows.info`, `windows.pslist`, `windows.handles --pid`, `windows.netstat`. The full commands are in the Volatility guide.

### 4. Disk (USB)

I didn't have a USB drive in class, so I watched this part. The steps are written up in the Autopsy guide: image with FTK Imager (E01 + verify hashes), then in Autopsy: New Case → Add Data Source → ingest modules → Deleted Files / Extension Mismatch / Timeline → tag → HTML report.

_To do: make my own test USB (copy files, delete some, rename a .jpg to .txt), image it, and add screenshots here._

## How to defend against it

- Block or alert on executable downloads over HTTP, and on newly registered or uncategorised domains (proxy / DNS filtering).
- EDR and application allow-listing, so `pusk.exe` can't run from Downloads or Temp.
- Detection: proxy logs showing `GET /*.exe`, and Sysmon Event ID 1 (process create) / 3 (network connection) from unusual paths.

## What I learned

- **Order of volatility:** capture RAM before you pull the plug, because fileless malware may only exist there.
- **Hash everything:** the evidence, the image and the extracted malware. The hash is what proves nothing changed.
- **Write blockers and Faraday bags** protect evidence from you and from remote wiping.
- **Deleted ≠ gone:** the data usually stays in unallocated space until it's overwritten. Once it's overwritten, it's gone.
- A suspicious packet or file is a **lead, not proof**. Confirm it, document it, then report it.

> ⚠️ Never run the malware sample outside an isolated VM, and never upload real case files or memory dumps anywhere public.
