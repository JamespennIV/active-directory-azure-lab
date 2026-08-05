# Active Directory on Azure Lab

## Project Overview

This project documents a hands-on lab provisioning a Windows Server virtual machine in Microsoft Azure, promoting it to an Active Directory Domain Controller, and building out a small departmental identity structure with organizational units, security groups, user accounts, and a baseline Group Policy Object for password and endpoint security.

The lab simulates a small organization deployed entirely on Azure infrastructure, covering the full path from VM provisioning to a functioning, GPO-hardened Active Directory domain.

---

## Business Scenario

A small organization needs its own on-premises-style Active Directory environment, built on Azure infrastructure instead of physical hardware. The environment needs to support:

- Department-based organizational structure (IT, Finance, HR, Sales)
- Role-based security group access
- Centralized user account provisioning
- Baseline password, session, and removable-storage security policy
- Routine account administration (password resets, unlocks, disablement)
- Auditability of the directory structure and account status

---

## Lab Objectives

- Provision a Windows Server VM in Azure and connect to it via RDP
- Install Active Directory Domain Services and promote the server to a Domain Controller
- Build a departmental OU structure and department-scoped security groups
- Script user account creation and group assignment in PowerShell
- Create and link a Group Policy Object enforcing baseline password and security settings
- Practice common AD administrative actions (password reset, account unlock, account disable)
- Run verification and audit queries to confirm the environment is configured correctly
- Document the build with sanitized screenshots for a portfolio-ready case study

---

## Tools Used

- Microsoft Azure (Virtual Machines, Networking)
- Windows Server 2025 Datacenter
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers
- Group Policy Management Console
- PowerShell / PowerShell ISE
- Markdown documentation
- GitHub

---

## Skills Demonstrated

- Azure virtual machine provisioning and remote administration
- Active Directory Domain Services deployment
- Domain and forest promotion
- Organizational unit design
- Security group scoping
- Scripted user provisioning (PowerShell)
- Group Policy Object creation and baseline hardening
- Password and account lockout policy configuration
- Account lifecycle administration (reset, unlock, disable)
- Directory auditing and verification
- Security documentation

---

## Lab Architecture

```
lab.local (Domain)
│
├── IT (OU)
│   ├── IT_Admins (Security Group)
│   └── Alice Chen
│
├── Finance (OU)
│   ├── Finance_Users (Security Group)
│   └── Bob Patel
│
├── HR (OU)
│   ├── HR_Users (Security Group)
│   └── Carol Jones
│
├── Sales (OU)
│   ├── Sales_Users (Security Group)
│   └── David Smith
│
└── Group Policy (linked at domain root)
    └── Security Policy
        ├── Minimum password length: 12
        ├── Password complexity: Enabled
        ├── Machine inactivity limit: 900 seconds
        └── Removable Storage Access: Restricted
```

---

## Lab Status

- [x] Azure VM provisioned (Windows Server 2025 Datacenter, Gen 2)
- [x] RDP access configured and verified
- [x] Active Directory Domain Services role installed
- [x] Group Policy Management tools installed
- [x] Server promoted to Domain Controller (`lab.local`)
- [x] Organizational units created (IT, Finance, HR, Sales)
- [x] Security groups created and scoped to departments
- [x] User accounts created and assigned to groups via PowerShell
- [x] GPO created and linked at the domain root
- [x] Password, session, and removable-storage policies configured
- [x] Common AD administrative actions practiced (reset, unlock, disable)
- [x] Audit and verification queries run
- [x] Screenshots sanitized and uploaded
- [x] Lab documentation finalized

---

## Completed Labs

| Lab | Description | Status |
| --- | --- | --- |
| [Lab 01](labs/01-create-configure-ad-domain-controller.md) | Create and Configure Active Directory on an Azure VM | Complete |

---

## Security Note

All screenshots used in this repository should be sanitized before upload. Sensitive information such as the VM administrator password, the DSRM password, subscription/tenant IDs, public IP addresses, hostnames, and any real credentials must be removed or blurred before anything is committed. Passwords used in this lab are placeholder/lab-only values and are not reused anywhere else.

---

## Key Takeaway

This project demonstrates a complete, portfolio-ready path from a bare Azure VM to a working Active Directory domain: infrastructure provisioning, domain promotion, departmental identity design, scripted account creation, and baseline Group Policy security — plus the routine administrative and audit tasks an IT support or systems administration role would actually be expected to perform on top of that environment.

---

## Video Walkthrough

[Watch the full build on Loom](https://www.loom.com/share/5dc6b292fc0e4e8b8fa402c511bba211)

