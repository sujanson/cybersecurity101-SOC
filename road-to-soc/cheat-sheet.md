# Cheat sheet: Linux vs Windows

| I want to… | Linux | Windows (PowerShell) |
| --- | --- | --- |
| See free disk space | `df -h` | `Get-Volume` |
| Find what fills the disk | `sudo du -h /var --max-depth=1 \| sort -h` | Explorer → folder sizes |
| Check RAM | `free -h` | `Get-ComputerInfo \| Select CsTotalPhysicalMemory` |
| See top processes | `top`, `ps aux --sort=-%cpu \| head` | `Get-Process \| Sort CPU -Desc \| Select -First 10` |
| See listening ports | `ss -tulpn` | `Get-NetTCPConnection -State Listen` |
| See who's logged in | `who`, `last` | `query user` |
| See failed logins | `sudo lastb`, `grep "Failed password" /var/log/auth.log` | `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625}` |
| Follow a log live | `tail -f /var/log/auth.log`, `journalctl -f` | Event Viewer → refresh |
| Search logs | `grep -i "word" file`, `journalctl -u ssh` | `Get-WinEvent ... \| Where-Object Message -match "word"` |
| Count by IP | `... \| awk '{print $X}' \| sort \| uniq -c \| sort -nr` | `... \| Group-Object X \| Sort Count -Desc` |
| OS / host info | `hostnamectl`, `uname -a` | `Get-ComputerInfo` |
| Running services | `systemctl list-units --type=service --state=running` | `Get-Service \| Where Status -eq Running` |

## Windows Event IDs to know

| ID | Meaning |
| --- | --- |
| 4624 / 4625 | Logon success / failure (Logon Type 2 = keyboard, 3 = network, 10 = RDP) |
| 4672 | Admin privileges assigned at logon |
| 4688 | New process created |
| 4720 / 4732 | User created / added to a group |
| 1102 | Audit log cleared |
| 7045 | New service installed |
| 4104 | PowerShell script block |
| Sysmon 1 / 3 / 11 | Process created / network connection / file created |
