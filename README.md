# SecureLab Lite: vulnerability discovery and OS hardening lab

A three-VM isolated lab in VMware Workstation 17 Pro: find a real misconfiguration with Nmap, harden Ubuntu and Windows 10, then prove the fix with a re-scan.

![VMware](https://img.shields.io/badge/VMware-Workstation_17_Pro-607078?style=flat-square&logo=vmware&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04_LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_10-Enterprise-0078D6?style=flat-square&logo=windows&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-2025.3-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-7.94-0E83CD?style=flat-square)

Full report: [`report.pdf`](report.pdf) (8 pages)

---

## The workflow

```
 1. Build        2. Discover        3. Assess              4. Harden               5. Verify
 3 VMs on a  ─►  Nmap -sV -T4   ─►  SSH accepts       ─►  sshd_config: keys   ─►  ssh-auth-methods
 host-only       ports 22, 3389     passwords (HIGH)       only; RDP limited;      → "publickey" only
 network                                                   guest disabled
```

## Lab environment

| VM | OS | IP | RAM | Role |
|---|---|---|---|---|
| Ubuntu-SecureLab | Ubuntu Server 22.04 LTS | 192.168.56.10 | 2 GB | Linux target |
| Win10-SecureLab | Windows 10 Enterprise (evaluation) | 192.168.56.11 | 4 GB | Windows target |
| Kali-Attacker | Kali Linux 2025.3 | 192.168.56.100 | 4 GB | Attacker |

Host-only network `192.168.56.0/24`, DHCP disabled, static IPs (netplan on Ubuntu), no route to the internet.

## 1. Baseline: least privilege

- Ubuntu: non-admin user `student` with restricted sudo; static IP via netplan
- Windows 10: non-admin `student` account, built-in Guest disabled, RDP limited to `student`

## 2. Discovery and finding

```bash
nmap -sV -T4 -p 22,3389 192.168.56.10-11
```

| Host | Service | Version |
|---|---|---|
| 192.168.56.10 | 22/tcp SSH | OpenSSH 8.9p1 |
| 192.168.56.11 | 3389/tcp RDP | Microsoft Terminal Services |

Finding (High): SSH on Ubuntu accepted password authentication, exposing it to brute force and credential stuffing ([MITRE T1110](https://attack.mitre.org/techniques/T1110/)).

```bash
nmap -p 22 --script ssh-auth-methods 192.168.56.10
#  Supported authentication methods: publickey, password
```

## 3. Hardening

`/etc/ssh/sshd_config`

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

Windows: RDP restricted to `student`, Guest account disabled, and a firewall rule allowing RDP only from 192.168.56.100.

## 4. Verification

```bash
nmap -p 22 --script ssh-auth-methods 192.168.56.10
#  Supported authentication methods: publickey
```

Password authentication is gone: an attacker now needs the private key, not a guessable password.

## Screenshots

<p align="center">
  <img src="screenshot_vm_running.png.png" width="48%" alt="Lab virtual machines running in VMware Workstation">
  <img src="screenshot_nmap.png.png" width="48%" alt="Nmap scan of port 22 from the Kali VM">
</p>
<p align="center">
  <img src="screenshot_ssh_hardening.png.png" width="48%" alt="sshd_config on Ubuntu showing PermitRootLogin no, AllowUsers student and PasswordAuthentication no">
  <img src="screenshot_windows_hardening.png.png" width="48%" alt="Windows 10 hardening settings">
</p>

## Outcomes

- SSH password authentication removed; key-only login enforced
- Root SSH login blocked; SSH limited to one named user
- RDP limited to an authorised non-admin user and a single source IP
- Guest account disabled
- Every change verified by a repeatable scan, not just by reading the config

## Skills demonstrated

Virtual lab design · network isolation · Nmap service discovery and NSE scripts · risk rating · Linux SSH hardening · Windows access control · evidence-based verification · technical report writing

## Next steps

Add `fail2ban`, run a CIS Benchmark scan (Lynis on Ubuntu, CIS-CAT on Windows), and forward auth logs to a SIEM, as in my [Home SOC Lab](https://github.com/rajul97/home-soc-lab).

---

[Rajul Gupta](https://github.com/rajul97) · MSc Cybersecurity, UWTSD London · [LinkedIn](https://linkedin.com/in/rajulgupta-cybersecurity/)
