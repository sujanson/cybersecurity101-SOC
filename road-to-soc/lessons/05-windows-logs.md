# Module 5: Windows logs

**Goal:** read Windows Event Logs and know the Event IDs that come up in SOC interviews.

## 5.1 Event Viewer

`Win+R` → `eventvwr.msc` → **Windows Logs**: Security, System, Application. PowerShell logs: Applications and Services Logs → Microsoft → Windows → PowerShell → Operational.

## 5.2 Event IDs

| ID | Log | Meaning | Why it matters |
| --- | --- | --- | --- |
| 4624 | Security | Successful logon | Who got in, how, from where |
| 4625 | Security | Failed logon | Brute force / password spraying |
| 4634 / 4647 | Security | Logoff | Session length |
| 4672 | Security | Admin privileges at logon | Admin activity |
| 4688 | Security | Process created | What ran |
| 4720 | Security | User created | Backdoor accounts |
| 4732 | Security | Added to local group | e.g. Administrators |
| 1102 | Security | Audit log cleared | Covering tracks |
| 7045 | System | Service installed | Persistence |
| 4104 | PowerShell Operational | Script block logged | Malicious scripts |

Logon Type: 2 = keyboard, 3 = network, 10 = RDP.

## 5.3 PowerShell (as Administrator)

```powershell
Get-Volume
Get-ComputerInfo | Select-Object OsName, OsVersion, CsTotalPhysicalMemory
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-NetTCPConnection -State Listen
Get-LocalUser

Get-WinEvent -LogName Security -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 5 | Format-List
```

## 5.4 Log more

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable /failure:enable
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml   # SwiftOnSecurity config
```

Sysmon: 1 = process created, 3 = network connection, 11 = file created.

## Exercise 5

1. Lock the VM, wrong password ×5, then log in.
2. `net user testuser P@ssw0rd123 /add` and `net localgroup Administrators testuser /add`
3. Find 4625, 4624, 4720, 4732 with `Get-WinEvent`, write the timeline, then `net user testuser /delete`.

### My notes

_..._
