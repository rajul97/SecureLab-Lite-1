# SecureLab Lite: vulnerability discovery and OS hardening lab

I built a small isolated lab with three VMs in VMware Workstation 17 Pro. I used Nmap to find a real misconfiguration, hardened Ubuntu and Windows 10, and then scanned again to confirm the fix worked.

![VMware](https://img.shields.io/badge/VMware-Workstation_17_Pro-607078?style=flat-square&logo=vmware&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04_LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_10-Enterprise-0078D6?style=flat-square&logo=windows&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-2025.3-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-7.94-0E83CD?style=flat-square)

Full report: [`report.pdf`](report.pdf) (8 pages)

---

## Workflow

1. **Build** – 3 VMs on a host-only network
2. **Discover** – `nmap -sV -T4` found ports 22 and 3389 open
3. **Assess** – SSH accepted password logins (rated High)
4. **Harden** – SSH set to key-only login, RDP restricted, Guest account disabled
5. **Verify** – `ssh-auth-methods` now shows only `publickey`

## Lab environment

| VM | OS | IP | RAM | Role |
|---|---|---|---|---|
| Ubuntu-SecureLab | Ubuntu Server 22.04 LTS | 192.168.56.10 | 2 GB | Linux target |
| Win10-SecureLab | Windows 10 Enterprise (evaluation) | 192.168.56.11 | 4 GB | Windows target |
| Kali-Attacker | Kali Linux 2025.3 | 192.168.56.100 | 4 GB | Attacker |

The VMs sit on a host-only network (`192.168.56.0/24`) with DHCP turned off and static IPs (set with netplan on Ubuntu). There is no route to the internet.

## 1. Baseline setup (least privilege)

- **Ubuntu:** a non-admin user called `student` with limited sudo rights, and a static IP set with netplan
- **Windows 10:** a non-admin `student` account, the built-in Guest account turned off, and RDP access limited to `student`

## 2. Discovery and finding

```bash
nmap -sV -T4 -p 22,3389 192.168.56.10-11
```

| Host | Service | Version |
|---|---|---|
| 192.168.56.10 | 22/tcp SSH | OpenSSH 8.9p1 |
| 192.168.56.11 | 3389/tcp RDP | Microsoft Terminal Services |

**Finding (High):** SSH on the Ubuntu VM allowed password logins. This leaves it open to brute-force and credential-stuffing attacks ([MITRE T1110](https://attack.mitre.org/techniques/T1110/)).

```bash
nmap -p 22 --script ssh-auth-methods 192.168.56.10
#  Supported authentication methods: publickey, password
```

## 3. Hardening

Changes made in `/etc/ssh/sshd_config`:

```
PermitRootLogin no
AllowUsers student
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
```

```bash
sudo sshd -t && sudo systemctl restart ssh
```

On Windows, I limited RDP to the `student` account, turned off the Guest account, and added a firewall rule so RDP only accepts connections from 192.168.56.100.

## 4. Verification

```bash
nmap -p 22 --script ssh-auth-methods 192.168.56.10
#  Supported authentication methods: publickey
```

Password login is now disabled. To get in, an attacker would need the private key, not just a guessed password.

## Screenshots

<p align="center">
  <img src="screenshot_vm_running.png.png" width="48%" alt="Lab virtual machines running in VMware Workstation">
  <img src="screenshot_nmap.png.png" width="48%" alt="Nmap scan of port 22 from the Kali VM">
</p>
<p align="center">
  <img src="screenshot_ssh_hardening.png.png" width="48%" alt="sshd_config on Ubuntu showing PermitRootLogin no, AllowUsers student and PasswordAuthentication no">
  <img src="screenshot_windows_hardening.png.png" width="48%" alt="Windows 10 hardening settings">
</p>

## Results

- SSH password login removed, so only key-based login works
- Root login over SSH blocked, and SSH limited to one user
- RDP limited to one non-admin user and one source IP
- Guest account disabled
- Each change was checked with a re-scan, not only by reading the config file

## Skills used

Virtual lab design, network isolation, Nmap service discovery and NSE scripts, risk rating, Linux SSH hardening, Windows access control, evidence-based verification, and technical report writing.

## Next steps

- Add `fail2ban`
- Run a CIS Benchmark scan (Lynis on Ubuntu, CIS-CAT on Windows)
- Send auth logs to a SIEM, like in my [Home SOC Lab](https://github.com/rajul97/home-soc-lab)

---

[Rajul Gupta](https://github.com/rajul97) · MSc Cybersecurity, UWTSD London · [LinkedIn](https://linkedin.com/in/rajulgupta-cybersecurity/)
