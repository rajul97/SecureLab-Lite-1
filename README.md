# SecureLab Lite – Cybersecurity Project

**Submitted by:** Rajul Gupta  
**Student ID:** 20550  
**Email:** rajulgupta97@gmail.com  
**Phone:** +91 9179870896  
**Date:** 08 November 2025

---

## Project Overview

This project demonstrates the **construction of a secure virtual lab** using **VMware Workstation 17 Pro**, consisting of:

- **Ubuntu Server 22.04 LTS** (Target)  
- **Windows 10 Enterprise Evaluation** (Target)  
- **Kali Linux 2025.3** (Attacker Platform)

The lab was used to:
1. Create **non-administrative users**
2. Perform **network discovery** using `nmap`
3. Identify **SSH vulnerability**
4. Apply **OS hardening**
5. **Verify fix** with re-scan
6. Document with **report + demo**

---

## Lab Environment

| Component | Specification |
|---------|---------------|
| **Hypervisor** | VMware Workstation 17 Pro |
| **Host OS** | Windows 11 Pro |
| **Network** | Host-Only (`192.168.56.0/24`) |
| **VMs** | Ubuntu (`192.168.56.10`) <br> Windows (`192.168.56.11`) <br> Kali (`192.168.56.100`) |

---

## Key Configurations

### Ubuntu Server
- Non-admin user: `student`
- Static IP: `192.168.56.10`
- SSH Hardening:
  - `PermitRootLogin no`
  - `AllowUsers student`
  - `PasswordAuthentication no`

### Windows 10
- Non-admin user: `student`
- Guest account disabled
- RDP access restricted to `student` only

### Kali Linux
- Used for Nmap scanning
- Commands:
  ```bash
  nmap -p 22 192.168.56.10
  nmap -p 22 --script ssh-auth-methods 192.168.56.10
