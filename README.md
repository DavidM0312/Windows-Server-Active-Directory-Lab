# David Minor | Systems Administrator

### Systems Administrator
**Windows Server • Active Directory • Microsoft 365 • Networking • IT Infrastructure**

Welcome to my GitHub portfolio!

I'm an IT professional with hands-on experience in technical support, endpoint troubleshooting, workstation deployments, and IT service management.

I'm actively developing my systems administration skills through practical home lab projects involving Windows Server, Active Directory, DNS, Group Policy, identity management, and enterprise-style network environments.

My goal is to transition into a **Systems Administrator** role, supporting secure, reliable, and scalable IT infrastructure.

---

## 🎓 Certifications

- 🏅 CompTIA A+
- 🛡️ CompTIA Security+
- 🔐 CompTIA CySA+

---

## 🖥️ Technical Skills

| Category | Technologies & Skills |
|---|---|
| Operating Systems | Windows Server 2025, Windows 11 |
| Identity Management | Active Directory, Organizational Units, User Accounts, Security Groups |
| Networking | TCP/IP, DNS, DHCP, VPN, Network Troubleshooting |
| Infrastructure | Hyper-V, Domain Controllers |
| Microsoft Technologies | Microsoft 365, Outlook, Teams |
| Systems Administration | Domain Joining, Account Administration, Access Management |
| IT Service Management | ServiceNow, ECMT, CA Service Desk|
| Endpoint Support | Imaging, BIOS Configuration, Hardware Diagnostics, Workstation Refreshes |
| Currently Learning | Group Policy, PowerShell, Windows Server Administration |

---

## 🚀 Systems Administration Home Lab

I maintain a virtualized Windows infrastructure environment to strengthen my practical administration, troubleshooting, and infrastructure management skills.

# 🏢 Enterprise System Administration Lab

## Lab Overview

This lab simulates a small enterprise IT environment built using Microsoft technologies. The environment is designed for hands-on experience with Active Directory, Windows Server administration, endpoint management, monitoring, backup and recovery, networking, and PowerShell automation.

## Infrastructure

| Server Name | Role | IP Address | Assignment |
|------------|------|------------|------------|
| DC01 | Active Directory, DNS, DHCP | 10.0.0.10 | Static |
| FS01 | File Server | 10.0.0.20 | Static |
| MECM01 | Microsoft Endpoint Configuration Manager (MECM/SCCM) | 10.0.0.30 | Static |
| MON01 | Monitoring Server | 10.0.0.40 | Static |
| BKP01 | Backup & Recovery Server | 10.0.0.50 | Static |
| WIN11-01 | Administrator Workstation | DHCP | Dynamic |
| WIN11-02 | User Workstation | DHCP | Dynamic |

---

## Network Configuration

| Component | Configuration |
|------------|---------------|
| Hypervisor | Hyper-V |
| Domain Name | corp.sysadminlab.local |
| Network Subnet | 10.0.0.0/24 |
| DNS Server | 10.0.0.10 |
| DHCP Scope | 10.0.0.100 - 10.0.0.200 |
| Server OS | Windows Server 2025 |
| Client OS | Windows 11 Enterprise |

---

## Environment Diagram

```text
                    CorpNet
                 10.0.0.0/24

                         │
                         │
     ┌─────────────────────────────────────┐
     │                                     │
     │  DC01       10.0.0.10    Static     │
     │  FS01       10.0.0.20    Static     │
     │  MECM01     10.0.0.30    Static     │
     │  MON01      10.0.0.40    Static     │
     │  BKP01      10.0.0.50    Static     │
     │                                     │
     │  WIN11-01   DHCP         Dynamic    │
     │  WIN11-02   DHCP         Dynamic    │
     └─────────────────────────────────────┘
```

---

## Services Implemented

### DC01
- Active Directory Domain Services (AD DS)
- DNS
- DHCP
- Organizational Units
- User Administration
- Group Administration
- Group Policy Management

### FS01
- File Shares
- NTFS Permissions
- Folder Access Management
- Department File Storage

### MECM01
- Operating System Deployment
- Software Deployment
- Patch Management
- Endpoint Inventory
- Device Management

### MON01
- Server Monitoring
- Network Monitoring
- Performance Monitoring
- Alert Management
- Infrastructure Health Monitoring

### BKP01
- Backup Jobs
- Recovery Testing
- Disaster Recovery
- System Restore Operations

---

## Active Directory Structure

```text
corp.sysadminlab.local

├── Users
│   ├── IT
│   ├── HR
│   └── Finance
│
├── Computers
│   ├── Servers
│   └── Workstations
│
├── Groups
│   ├── IT_Admins
│   ├── HR_Users
│   └── Finance_Users
│
└── Service Accounts
```

---

## Skills Demonstrated

- Windows Server Administration
- Active Directory Administration
- DNS Administration
- DHCP Administration
- Group Policy Management
- Microsoft Endpoint Configuration Manager (MECM/SCCM)
- File Server Administration
- Infrastructure Monitoring
- Backup and Recovery
- PowerShell Automation
- Identity and Access Management (IAM)
- Network Troubleshooting
- Endpoint Management

---

## Technologies

- Windows Server 2025
- Windows 11 Enterprise
- Hyper-V
- Active Directory
- DNS
- DHCP
- Group Policy
- MECM / SCCM
- Microsoft 365
- PowerShell
- PRTG / SolarWinds
- Veeam Backup & Replication

---

> All systems are deployed and managed within an isolated enterprise lab environment for system administration training, testing, and professional development.
---

## 📂 Featured Projects

### Project 01 — Windows Server 2025 File Server and Access Control

**Technologies:** Windows Server 2025, VirtualBox, Active Directory Domain Services (AD DS), DNS, SMB, NTFS, Windows 11

**Overview:**

I built FS01 (File Server) as a Windows Server 2025 member server in my VirtualBox lab and joined it to the `sysadminlab.local` domain. This three-part project covers preparing FS01 to host shared folders, controlling access with Active Directory security groups, and testing permissions from a domain-joined Windows 11 client.

**Key Accomplishments:**
- Deployed FS01 in VirtualBox and configured its network and DNS settings.
- Joined FS01 to the `sysadminlab.local` domain and placed it in the Servers organizational unit (OU).
- Verified connectivity and DNS resolution between FS01 and the domain controller, DC01.



**Project Documentation:**

📁 [Part #1 View Project](File-Server-Project)
📁 [Part #2 View Project](https://github.com/DavidM0312/Windows-Server-Active-Directory-Lab/blob/main/Screenshot%202026-11-18%20103538_edited.png)
🎥 [Part #1 Watch Lab Walkthrough](https://youtu.be/N492Ys85viI)

**Skills Demonstrated:** Server Deployment, Active Directory, DNS, Infrastructure Configuration

---

### Project 02 — Creating the shared departmental folders

**Technologies:** Active Directory Users and Computers, Windows Server

**Overview:**

This lab is about creatinf the folders. sjare thek using smb configutr avtibe directory security froups and ntds oermissions add samep,e company foles and test access from winddows 11

**Key Accomplishments:**
- Created departmental Organizational Units.
- Created and configured employee accounts.
- Configured user account properties.
- Practiced security group membership management.
- Organized directory objects according to department.

**Project Documentation:**

📁 [View Project](#)  - Coming soon
🎥 [Watch Lab Walkthrough](#) - Coming Soon

**Skills Demonstrated:** Identity Management, Active Directory Administration, Security Groups

---

## 🛠️ Upcoming Projects

My ongoing learning roadmap includes:

- [ ] Configure and deploy Group Policy Objects (GPOs)
- [ ] Configure shared folders and NTFS permissions
- [ ] Practice PowerShell user administration
- [ ] Implement account password and lockout policies
- [ ] Configure DHCP services
- [ ] Practice Windows Server backup and recovery
- [ ] Implement Windows Server security hardening
- [ ] Explore Microsoft Entra ID and hybrid identity

Each project will include documentation, configuration steps, troubleshooting notes, and a recorded walkthrough when available.

---

## 🎥 Video Demonstrations

I document my projects with practical demonstrations explaining:

1. The objective of the lab.
2. The technologies involved.
3. My configuration process.
4. Problems encountered and how I resolved them.
5. How the skills apply to real-world IT environments.

| Project | Documentation | Video |
|---|---|---|
| Domain Controller Setup | Test - [README](#) | [Watch](#) |
| Active Directory Management |  Coming Soon  |  Coming Soon |
| Windows 11 Domain Join | Coming Soon |  Coming Soon |
| Group Policy Configuration | Coming Soon | Coming Soon |
| PowerShell Administration | Coming Soon | Coming Soon |

---

## 💼 Professional Experience

### IT Support & Endpoint Administration

Experience supporting enterprise IT environments through:

- Troubleshooting Windows hardware and software issues.
- Performing workstation imaging and deployments.
- Supporting operating system configuration and updates.
- Diagnosing endpoint and BIOS-related issues.
- Managing and documenting ServiceNow incidents and requests.
- Tracking computer assets, inventory, and deployment status.
- Supporting Microsoft 365 applications and end users.
- Documenting technical procedures and troubleshooting results.

My professional experience provides a foundation for transitioning into Windows Server and infrastructure administration.

---

## 🎯 Career Objective

**Target Role: Junior Systems Administrator**

I am focused on building the technical expertise required to administer and support enterprise Windows environments.

My primary development areas include:

- Windows Server Administration
- Active Directory and Group Policy
- Identity and Access Management
- PowerShell Automation
- DNS, DHCP, and TCP/IP Networking
- Infrastructure Troubleshooting
- System Security and Operational Reliability

I believe the best way to develop technical expertise is through consistent practice, clear documentation, and practical problem-solving.

---

## 📫 Connect With Me

**David Minor**  
Aspiring Systems Administrator  
Washington, DC Metropolitan Area

- 💻 GitHub: [My GitHub Profile](https://github.com/DavidM0312)
- 💼 LinkedIn: Add your LinkedIn profile URL
- 📧 Professional Email: Add your preferred contact email

---

### 💡 My Philosophy

"Build it. Break it. Troubleshoot it. Fix it. Document it."

**Always learning. Always improving. Building toward Systems Administration.**
