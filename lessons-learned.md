# Lessons Learned — Active Directory on Azure Lab

## What went well

- Standing up the full path from a bare Azure VM to a working, GPO-hardened Active Directory domain in one lab session confirmed the sequencing: VM → AD DS role → promotion → OUs/groups/users → GPO → verification.
- Scripting user creation and group assignment in PowerShell instead of the GUI made the process repeatable and much faster to redo if something needed correcting.
- Verifying each milestone before moving to the next (VM deployed, AD DS installed, domain promoted, users/groups created, GPO applied) caught problems early instead of letting them cascade into later steps.

## What was challenging

- Small PowerShell syntax mistakes — spacing, parameter names — were the most common source of script failures. The fastest recovery was fixing one issue at a time and re-running rather than rewriting the whole script.
- Waiting for full completion of long-running steps (VM deployment, domain controller promotion and reboot) before proceeding was easy to rush past, which risked working against a server that wasn't actually ready yet.
- Scoping the removable-storage restriction required thinking about legitimate business workflows it could block, not just the security benefit of restricting it.
- The Finance security group was first created under the wrong name. Caught during manual verification in Active Directory Users and Computers, and renamed to `Finance_Users` before moving on.
- The scripted password reset for a test account initially failed with a `Set-ADAccountPassword: parameter cannot be found` error — reading the error message carefully pointed straight to the fix.

## What I'd do differently next time

- Keep a running lab worksheet (usernames, group names, OU paths, GPO settings) from the start instead of reconstructing it afterward.
- Use a consistent naming convention across resource groups, VMs, OUs, groups, and users from the first step, rather than adjusting it partway through.
- Treat the DSRM password and VM administrator credentials as high-value secrets immediately — record them securely and never reuse them, even in a lab.
- Deploying the VM as an Azure Spot instance kept the lab within the Azure for Students subscription's free-tier limits — worth doing from the start on any future student-subscription lab rather than defaulting to standard pricing.

## Next steps for this lab environment

- Add Conditional Access / MFA on top of the existing identity structure.
- Introduce OU-level GPOs to override the domain-root baseline for specific departments.
- Practice a full onboarding/offboarding workflow (create → assign → disable → delete) against the existing OU/group structure.
