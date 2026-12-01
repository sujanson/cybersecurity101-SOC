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

_..._
