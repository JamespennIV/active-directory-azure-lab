# Screenshots — Lab 01: Create and Configure Active Directory on an Azure VM

Sanitized evidence screenshots for [Lab 01](../../labs/01-create-configure-ad-domain-controller.md). Filenames are numbered to match the [Steps Performed](../../labs/01-create-configure-ad-domain-controller.md#steps-performed) list in the lab file, one screenshot per step.

| # | Step (from Steps Performed) | Filename |
| --- | --- | --- |
| 1 | Created an Azure account and a new resource group for the lab | `01-azure-account-resource-group.png` |
| 2 | Provisioned VM1 with at least 2 vCPU / 4 GB RAM | `02-vm-provisioning-vcpu-ram.png` |
| 3 | Configured the local administrator account and allowed inbound RDP | `03-vm-admin-account-rdp-port.png` |
| 4 | Connected over RDP and confirmed access to the Windows Server desktop | `04-rdp-connect-server-manager.png` |
| 5 | Installed the Active Directory Domain Services role | `05-ad-ds-role-installed.png` |
| 6 | Installed the Group Policy Management tools via PowerShell | `06-gpmc-tools-powershell-install.png` |
| 7 | Promoted the server to a Domain Controller (`lab.local`) | `07-domain-controller-promotion-reboot.png` |
| 8 | Reconnected after reboot and confirmed ADUC loaded correctly | `08-aduc-post-reboot-domain-loaded.png` |
| 9 | Created organizational units for IT, Finance, HR, and Sales | `09-organizational-units-created.png` |
| 10 | Created a department-scoped security group in each OU | `10-security-groups-created.png` |
| 11 | Scripted user creation and group assignment in PowerShell ISE | `11-powershell-user-creation-script.png` |
| 12 | Verified user and group creation, correcting script errors | `12-user-group-verification.png` |
| 13 | Created the `Security Policy` GPO, linked at the domain root | `13-gpo-security-policy-created.png` |
| 14 | Configured password, inactivity-lock, and removable-storage settings | `14-gpo-settings-configured.png` |
| 15 | Practiced account administration and ran verification/audit queries | `15-account-admin-and-audit-queries.png` |

## Sanitization applied

Every screenshot was reviewed and edited before upload. The following were redacted (blacked out) wherever they appeared:

- Azure public IP address of the VM (shown in the RDP session title bar and in the VM's Networking properties)
- Azure subscription ID and tenant domain (visible in the portal URL bar)
- Signed-in account email / directory name (top-right corner of the Azure portal)
- The plaintext lab password used in the `ConvertTo-SecureString` command in the PowerShell ISE user-creation script

Nothing else was altered — window layout, timestamps, and command output are otherwise shown as captured. Passwords used in this lab are placeholder/lab-only values and are not reused anywhere else; see the [Security Note](../../README.md#security-note) in the repo README for the full policy.
