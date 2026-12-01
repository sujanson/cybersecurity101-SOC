# Networking & post-install

How to connect the VMs so attacks work but nothing leaks to your real home network.

## Network modes in UTM

| Mode | What it does | Use for |
| --- | --- | --- |
| **Shared Network** | VMs talk to each other and reach the internet through the Mac | Early setup, updates, downloading tools |
| **Host Only** | VMs talk to each other and the Mac, but **not** the internet or your home LAN | Once you start real attacks — fully isolated |
| **Bridged** | VM gets an IP on your real home network | ⚠️ Avoid for target VMs |

**Recommended:** Shared while installing and updating, then switch the target VMs (especially Metasploitable2) to Host Only before you attack them.

## Find each VM's IP

```bash
ip a            # Linux (Kali, Ubuntu, Metasploitable2)
ipconfig        # Windows
```

My UTM lab usually sits in `192.168.64.0/24`. Record the IPs and logins in [`../../TOOLKIT.md`](../../TOOLKIT.md) so they're one Ctrl+F away.

## After every install — checklist

- [ ] Take a **UTM snapshot** of the VM once it's clean and configured (roll back after attacks)
- [ ] `sudo apt update && sudo apt full-upgrade` on Kali and Ubuntu
- [ ] Record the VM's IP and login in your notes
- [ ] Confirm Kali can reach each target (`ping <target-ip>`)

## Windows-PC alternative

If you ever build this on a Windows PC instead of the Mac: use **VirtualBox** (free) or **VMware Workstation**, and because a Windows PC is x86 you can use the **prebuilt Intel VM images** for Kali and Metasploitable2 directly — no ARM images, no emulation needed.
