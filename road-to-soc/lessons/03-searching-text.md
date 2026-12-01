# Module 3: Reading and searching text

**Goal:** pull the important lines out of a 100,000-line log.

## 3.1 Viewing files

```bash
cat file.log
less file.log          # Space = page, / = search, n = next, q = quit
head -n 20 file.log
tail -n 20 file.log    # newest entries
tail -f file.log       # follow live
wc -l file.log
```

## 3.2 grep

```bash
grep "Failed" auth.log
grep -i "failed" auth.log          # ignore case
grep -c "Failed" auth.log          # count
grep -v "CRON" syslog              # remove noise
grep -E "Failed|Invalid" auth.log
grep -r "password" /etc 2>/dev/null
```

## 3.3 Pipes

```bash
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head
```

1. `grep` keeps failed logins
2. `awk` prints the attacker IP (4th word from the end)
3. `sort` groups identical IPs
4. `uniq -c` counts them
5. `sort -nr` biggest first
6. `head` top 10

## 3.4 cut and awk

```bash
cut -d: -f1 /etc/passwd
awk '{print $1, $2, $3}' auth.log
awk -F: '$3 >= 1000 {print $1}' /etc/passwd   # human users only
```

## Exercise 3

List every user in `/etc/passwd` whose shell is `/bin/bash`. Count lines in `/var/log/syslog` containing "error" (any case).

### My notes

_..._
