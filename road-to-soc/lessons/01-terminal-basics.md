# Module 1: Terminal basics

**Goal:** move around the filesystem and get help without leaving the terminal.

## 1.1 Where am I, what's here

```bash
whoami            # which user I'm logged in as
pwd               # where I am
ls -la            # list everything, including hidden files
cd /var/log       # absolute path
cd ..             # up one folder
cd ~              # home
```

| Folder | What lives there |
| --- | --- |
| /var/log | System and application logs |
| /etc | Configuration files |
| /home | Users' folders |
| /tmp | Temporary files (attackers love dropping tools here) |
| /root | Admin's home |

## 1.2 Getting help

```bash
man ls            # manual (q to quit, / to search)
ls --help
which nmap
history
```

Tab = autocomplete · ↑ = last command · Ctrl+C = stop · Ctrl+R = search history

## 1.3 Files and permissions

```bash
mkdir lab && cd lab
echo "hello SOC" > test.txt     # overwrite
echo "line 2" >> test.txt       # append
cp test.txt copy.txt; mv copy.txt renamed.txt; rm renamed.txt
ls -l test.txt                  # -rw-r--r-- = owner/group/others
sudo head -3 /etc/shadow        # password hashes, root only
```

## Exercise 1

In `ls -l /etc/passwd /etc/shadow`, who can read each file? Why does an attacker want `/etc/shadow`?

### My notes

_..._
