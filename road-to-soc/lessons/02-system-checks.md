# Module 2: Checking the system

**Goal:** answer "what is this machine doing right now?" in under a minute.

## 2.1 Disk space

```bash
df -h                                     # free space per disk (Size, Used, Avail, Use%)
df -h /
du -sh /var/log                           # size of one folder
sudo du -h /var --max-depth=1 | sort -h   # biggest subfolders
lsblk                                     # disks and partitions
```

A full disk stops logging = lost evidence. SOCs alert on it.

## 2.2 Memory and CPU

```bash
free -h                 # RAM: total, used, available (human-readable)
free -m                 # same, in megabytes
cat /proc/meminfo       # the full, detailed memory breakdown (where the numbers come from)
grep -i memtotal /proc/meminfo   # just the total RAM line
vmstat -s               # memory + system stats as a list
sudo dmidecode -t memory | grep -i size   # physical RAM sticks (what UTM allocated)
uptime            # uptime + load average
nproc
top               # Shift+M = by memory, Shift+P = by CPU
htop
```

`free -h` is the quick one. `/proc/meminfo` is a live file the kernel keeps updated — it's the source `free` reads from.

## 2.3 Processes

```bash
ps aux
ps aux | grep ssh
ps aux --sort=-%cpu | head
pstree -p                 # who started what
sudo kill <PID>
```

Red flags: odd names, processes running from /tmp, a web server spawning a shell (`apache2` → `bash`).

## 2.4 Users and logins

```bash
who; w
last              # login history
sudo lastb        # FAILED logins
cut -d: -f1 /etc/passwd
id
```

## 2.5 Network

```bash
ip a; ip r
ss -tulpn         # listening ports + owning program
sudo ss -tnp      # active connections
ping -c 4 8.8.8.8
```

## 2.6 System info

```bash
hostnamectl
uname -a           # everything: kernel name, version, host, date, architecture
uname -m           # just the machine architecture (aarch64 = ARM64 on Apple Silicon VMs)
uname -r           # just the kernel release/version
cat /etc/os-release
systemctl list-units --type=service --state=running
```

`uname -a` prints it all in one line; `-m` and `-r` pull out just the architecture or kernel when that's all you need. On your UTM VMs `uname -m` shows `aarch64` (ARM64) — that's why Metasploitable2 (x86) had to be emulated.

## Exercise 2: the 60-second host check

On Ubuntu run `hostnamectl`, `uptime`, `df -h /`, `free -h`, `who`, `ss -tulpn`, `ps aux --sort=-%cpu | head -5`. Summarise the machine in 5 lines. Then from Kali run `nmap -sV <ubuntu-ip>` and compare with `ss -tulpn`.

### My notes

**Hosts:** Kali (`kali`, arm64, QEMU/UTM VM) is the attacker; Ubuntu (`sujanserver`, `192.168.64.6`) runs my Wazuh SIEM.

**`ss -tulpn` — Ubuntu was busier than Kali, because it's running Wazuh:**

| Port | Service | Bound to | Reachable from network? |
| --- | --- | --- | --- |
| 1514 | Wazuh agent comms | 0.0.0.0 | yes |
| 1515 | Wazuh agent enrollment | 0.0.0.0 | yes |
| 55000 | Wazuh API | 0.0.0.0 | yes |
| 443 | Wazuh dashboard (HTTPS) | 0.0.0.0 | yes |
| 9200 / 9300 | Wazuh indexer | 127.0.0.1 | no (localhost only) |
| 631 / 53 / 323 | CUPS / DNS / chrony | 127.0.0.1 | no |

Kali had: 22 (SSH), 80 (web), 3306 (MySQL, localhost-only), 8834 (Nessus UI).

**`ss` vs `nmap` — the key lesson:**
- `ss` on the host = the full truth, every listener including localhost-only.
- A plain `nmap` from Kali only scans the ~1000 most common ports, so it saw just 443. The Wazuh ports (1514/1515/55000) are uncommon high ports → need `nmap -p-` or name them explicitly (`-p 443,1514,1515,55000`, no spaces).
- Localhost-bound ports (9200, 9300) never show to nmap from another machine — that's correct, they're not exposed.

**Don't trust the SERVICE column:** plain nmap labels ports from a static table (IANA). Port 1514 showed as `fujitsu-dtcns`, but it's actually Wazuh — nmap just printed the registered name. Use `-sV` to probe, or `sudo ss -tulpn` on the host to see the real process.

**Blue-team note:** a port scan isn't in normal logs (half-open SYN scan never completes) — detecting it needs a tool (firewall logging, Suricata → Wazuh). A wrong-username SSH login *does* log to `/var/log/auth.log` as `Failed password for invalid user ... from <IP>` — the "invalid user" + external source IP are the attacker tells (Wazuh rules 5710 / 5712).

_..._
