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

**/etc/passwd** (`-rw-r--r--`, 644): everyone can read it. Owner (root) can also write; others read-only.

**/etc/shadow** (`-rw-r-----`, 640): owner **root** read+write, group **shadow** read only, others nothing.

**Why the attacker wants it:** `/etc/shadow` stores the **password hashes**. If an attacker can read it, they copy the hashes and crack them offline (John the Ripper, hashcat) instead of guessing against the live login.

Background: passwords used to be hashed inside `/etc/passwd`, but since that file must be world-readable (programs look up usernames there), the hashes were moved out into root-only `/etc/shadow`. So `/etc/passwd` = account info (user, UID, home, shell); `/etc/shadow` = the hashes. On Metasploitable, dumping and cracking `/etc/shadow` after getting root is a classic next step.
