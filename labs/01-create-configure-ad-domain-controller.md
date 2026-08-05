# Lab 01: Create and Configure Active Directory on an Azure Virtual Machine

## Objective

Provision a Windows Server virtual machine in Azure, promote it to an Active Directory Domain Controller, build a departmental organizational unit and security group structure, provision user accounts via PowerShell, and apply a baseline Group Policy Object for password and endpoint security.

---

## Scenario

A small lab organization needs its own Active Directory environment built entirely on Azure infrastructure. The build starts from a blank Windows Server VM and ends with a functioning single-domain forest (`lab.local`), four departmental OUs, department-scoped security groups, four provisioned users, and a linked GPO enforcing baseline password, session-lock, and removable-storage policy.

---

## Environment

| Component | Description |
| --- | --- |
| Cloud Platform | Microsoft Azure |
| VM Operating System | Windows Server 2025 Datacenter, Gen 2 |
| VM Size | Minimum 2 vCPU / 4 GB RAM |
| Pricing Model | Azure Spot instance (cost savings under the Azure for Students subscription) |
| Domain Name | `lab.local` |
| Forest Type | New forest |
| DSRM Password | Set and recorded securely during promotion |
| Primary Focus | AD DS deployment, OU/group/user provisioning, GPO baseline hardening |

---

## Steps Performed

1. Created an Azure account and a new resource group (`rg-ad-lab`) for the lab.
2. Provisioned a Windows Server 2025 Datacenter VM (`VM1`) with at least 2 vCPU / 4 GB RAM.
3. Configured a local administrator account and allowed inbound RDP (3389).
4. Connected to the VM over Remote Desktop and confirmed access to the Windows Server desktop.
5. Installed the Active Directory Domain Services role via Server Manager.
6. Installed the Group Policy Management tools via PowerShell.
7. Promoted the server to a Domain Controller, creating a new forest rooted at `lab.local`, and recorded the DSRM password.
8. Reconnected after the automatic reboot and confirmed Active Directory Users and Computers loaded correctly.
9. Created organizational units for IT, Finance, HR, and Sales.
10. Created a department-scoped security group in each OU (`IT_Admins`, `Finance_Users`, `HR_Users`, `Sales_Users`).
11. Used PowerShell ISE to script user creation for four lab users and assign each to their department group.
12. Verified user and group creation in Active Directory Users and Computers, correcting and re-running script sections where syntax errors occurred.
13. Created a Group Policy Object (`Security Policy`) linked at the domain root.
14. Configured minimum password length, password complexity, machine inactivity lock timeout, and removable storage restrictions in the GPO.
15. Practiced routine account administration — password reset, account unlock, account disable — and ran verification/audit queries against the domain.

---

## Organizational Units Created

| OU | Purpose |
| --- | --- |
| IT | IT department users and administrators |
| Finance | Finance department users |
| HR | HR department users |
| Sales | Sales department users |

---

## Security Groups Created

| Group Name | Type | OU | Purpose |
| --- | --- | --- | --- |
| IT_Admins | Security | IT | IT department access and administration |
| Finance_Users | Security | Finance | Finance department access |
| HR_Users | Security | HR | HR department access |
| Sales_Users | Security | Sales | Sales department access |

---

## User Accounts Created

| User | OU | Group Membership |
| --- | --- | --- |
| Alice Chen | IT | IT_Admins |
| Bob Patel | Finance | Finance_Users |
| Carol Jones | HR | HR_Users |
| David Smith | Sales | Sales_Users |

All accounts were created with `New-ADUser` in PowerShell, using a shared secure-password variable for the lab and `-Enabled $true`.

---

## Group Policy Configuration

GPO name: **Security Policy** — linked at the `lab.local` domain root.

| Setting | Value | Location |
| --- | --- | --- |
| Minimum password length | 12 characters | Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy |
| Password complexity requirements | Enabled | Account Policies > Password Policy |
| Interactive logon: machine inactivity limit | 900 seconds | Local Policies > Security Options |
| Removable Storage Access | Restricted | Administrative Templates > System > Removable Storage Access |

---

## Administrative Actions Practiced

- Reset a user account password
- Unlocked a locked user account
- Disabled a user account (offboarding scenario)
- Confirmed account status after each action using Active Directory tools

---

## Verification & Audit Queries

- Queried for inactive users based on last logon date against a defined cutoff
- Retrieved domain controller information to confirm the server was functioning correctly
- Listed organizational units to confirm directory structure
- Confirmed user and group memberships were accurate
- Checked Group Policy inheritance to confirm the GPO was linked and applying at the domain root

---

## Security Concepts Practiced

- Active Directory Domain Services deployment and forest/domain promotion
- Organizational unit design and departmental segmentation
- Security group scoping and least-privilege access grouping
- Scripted, repeatable user provisioning
- Baseline Group Policy hardening (password policy, session lock, removable media control)
- Account lifecycle administration (reset, unlock, disable)
- Directory auditing and verification

---

## Evidence

Screenshots for this lab are stored in:

```text
/screenshots/lab-01-ad-domain-controller/
```

Screenshots should be sanitized before upload — remove or blur the VM administrator password, DSRM password, public IP address, tenant/subscription identifiers, and any other real credentials before committing.

---

## Outcome

A single-domain Active Directory forest (`lab.local`) was successfully built on an Azure-hosted Windows Server VM, complete with a four-department OU structure, scoped security groups, scripted user provisioning, and a linked GPO enforcing baseline password, session-lock, and removable-storage security. Routine administrative actions and directory audit queries were practiced and verified against the finished environment.

---

## Lessons Learned

Building the domain from a bare VM end-to-end reinforced how much of real AD administration is sequencing and verification: each major milestone (VM created, AD DS installed, domain promoted, users/groups created, GPO applied) needs to be confirmed before moving to the next, since a failure early on cascades into every step after it.

Scripting user creation in PowerShell instead of clicking through the GUI for each account made the process repeatable and far less error-prone once the syntax was correct — though small mistakes in parameter names or spacing were the most common source of failures, and the fastest fix was correcting one issue at a time rather than rewriting the whole script.

A consistent naming convention across resource groups, VMs, OUs, groups, and users made the environment much easier to navigate and document. The DSRM password and VM administrator credentials were treated as high-value secrets throughout — recorded securely and never reused — and removable storage restrictions were scoped carefully to avoid blocking legitimate workflows a real organization would need.

Two real mistakes happened during the build and were corrected on the spot rather than edited out:

- The Finance security group was initially created under the wrong name. The mistake was caught during verification in Active Directory Users and Computers and the group was renamed to `Finance_Users` before continuing.
- The scripted password reset for a test account initially failed with a `Set-ADAccountPassword: parameter cannot be found` error. Reviewing the error message pointed to the fix, and the command ran successfully once corrected.

Using an Azure Spot instance for the VM kept the lab within the Azure for Students subscription's free-tier limits — a useful cost consideration for anyone rebuilding this lab on a similar student or personal subscription.
