# Security Policy Summary — `lab.local`

GPO: **Security Policy**, linked at the domain root and applied to all computer objects in `lab.local`.

| Category | Setting | Value |
| --- | --- | --- |
| Password Policy | Minimum password length | 12 characters |
| Password Policy | Password must meet complexity requirements | Enabled |
| Security Options | Interactive logon: machine inactivity limit | 900 seconds (15 minutes) |
| Removable Storage Access | All removable storage classes | Deny access (restricted) |

## Rationale

- **12-character minimum / complexity enabled** — raises resistance to brute-force and credential-stuffing attempts beyond Windows' legacy 7–8 character defaults.
- **900-second inactivity lock** — reduces the window an unattended, unlocked session is exploitable on shared or open office equipment.
- **Removable storage restriction** — reduces the risk of uncontrolled data exfiltration or unmanaged media introducing malware, while still allowing exceptions to be scoped by OU/group if a department has a legitimate business need.

## Scope

Linked at the `lab.local` domain root, so it applies to all computer objects unless a future OU-level GPO overrides it. No security filtering or WMI filtering was applied in this lab.
