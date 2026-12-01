# Module 4: Linux logs

**Goal:** know where Linux records events, read a log line, investigate an attack I create myself.

## 4.1 Anatomy of a log line

```text
Dec  1 09:42:13 sujanserver sshd[2210]: Failed password for invalid user admin from 192.168.64.5 port 51122 ssh2
```

| Part | Meaning |
| --- | --- |
| Dec  1 09:42:13 | When |
| sujanserver | Host |
| sshd[2210] | Program + PID |
| Failed password for invalid user admin | What happened |
| from 192.168.64.5 port 51122 | Where from |

## 4.2 Where logs live (Ubuntu)

| File | Records |
| --- | --- |
| /var/log/auth.log | Logins, SSH, sudo, user changes |
| /var/log/syslog | General system messages |
| /var/log/kern.log | Kernel / firewall drops |
| /var/log/apt/history.log | Installed / removed software |
| /var/log/apache2/access.log | Web requests (SQLi, XSS attempts) |
| /var/log/ufw.log | Firewall blocks |

**Kali:** no auth.log by default. Use `journalctl` or `sudo apt install rsyslog`.

## 4.3 journalctl

```bash
sudo journalctl -n 50
sudo journalctl -f
sudo journalctl -u ssh
sudo journalctl --since "1 hour ago"
sudo journalctl --since today -p err
sudo journalctl _COMM=sudo
sudo journalctl --disk-usage
```

## 4.4 Lab: SSH brute force

1. Ubuntu: `sudo apt install openssh-server -y`, note IP with `ip a`
2. Ubuntu, second terminal: `sudo tail -f /var/log/auth.log`
3. Kali: `hydra -l admin -P /usr/share/wordlists/fasttrack.txt ssh://<ubuntu-ip> -t 4`
4. Investigate:

```bash
grep -c "Failed password" /var/log/auth.log
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr
grep "Failed password" /var/log/auth.log | grep -oP 'for (invalid user )?\K\S+' | sort | uniq -c | sort -nr
grep "Accepted" /var/log/auth.log     # did any login succeed?
```

## Exercise 4: first incident report

Write it up in [`../write-ups/`](../write-ups/) using the template.

### My notes

_..._
