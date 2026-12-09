# Microsoft Defender for Office 365 — Anti-Phishing Protection

## Objective
Configure a department-specific anti-phishing policy for a simulated Finance team and validate legitimate mail delivery and quarantine of an authorized impersonation test.

## Environment
- Microsoft 365 Business Premium lab tenant
- Microsoft Defender portal, Exchange Admin Center, Exchange Online PowerShell, Outlook and an external test mailbox

## Implementation
The custom policy `WilyTech - Finance Anti-Phishing` was assigned to the Finance Microsoft 365 group. Its custom-policy priority was 0. The phishing threshold was 3 (More Aggressive). User impersonation protection covered two test identities. Owned-domain protection, mailbox intelligence, spoof intelligence and safety tips were enabled. User/domain impersonation and mailbox intelligence detection actions were configured to quarantine. DMARC quarantine and reject actions were also configured to quarantine.

## Troubleshooting
The portal initially showed only the default policy, but creating another policy with the same name returned a duplicate-name error. Exchange Online PowerShell revealed the existing custom policy. Importing the module initially failed because script execution was disabled. A process-scoped RemoteSigned execution policy allowed the module to load without permanently changing the machine policy. After connecting, the policy was inspected and an enabled anti-phishing rule targeting the Finance group was created. The custom policy then appeared in Defender as On. Group membership was verified through the graphical portal after a later PowerShell command was unavailable.

Commands used for module setup and discovery:
```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline
Get-AntiPhishPolicy | Format-Table Name,IsDefault
Get-AntiPhishRule | Format-Table Name,State,Priority
```

## Validation results
| Test | Observed result |
|---|---|
| Legitimate internal email | Delivered to recipient Inbox; confirmed by Message Trace |
| Authorized external impersonation test | Quarantined; Defender reason: Phish |
| Policy attribution | WilyTech - Finance Anti-Phishing |
| Message Trace for test message | Not yet delivered; status confirms quarantine |

The evidence confirms the custom policy acted, but does not establish the exact detection engine. The quarantined message was not released at the time of validation. Retention shown was 15 days. Restore the external mailbox display name after testing; restoration was not independently verified.

## Evidence

### Duplicate Policy
![01-duplicate-policy](screenshots/01-duplicate-policy.png)

### Execution Policy Error
![02-execution-policy-error](screenshots/02-execution-policy-error.png)

### Policy Discovery
![03-policy-discovery](screenshots/03-policy-discovery.png)

### Policy Enabled
![04-policy-enabled](screenshots/04-policy-enabled.png)

### Policy Scope
![05-policy-scope](screenshots/05-policy-scope.png)

### Protection Settings
![06-protection-settings](screenshots/06-protection-settings.png)

### Quarantine Actions
![07-quarantine-actions](screenshots/07-quarantine-actions.png)

### Safety Tips
![08-safety-tips](screenshots/08-safety-tips.png)

### Finance Members
![09-finance-members](screenshots/09-finance-members.png)

### Legitimate Message Trace
![10-legitimate-message-trace](screenshots/10-legitimate-message-trace.png)

### Quarantine List
![11-quarantine-list](screenshots/11-quarantine-list.png)

### Quarantine Policy Details
![12-quarantine-policy-details](screenshots/12-quarantine-policy-details.png)

### Blocked Message Trace
![13-blocked-message-trace](screenshots/13-blocked-message-trace.png)

## Skills demonstrated
Email security administration, policy scoping, Exchange Online troubleshooting, message tracing, quarantine investigation and controlled security validation. Screenshots contain redactions of email addresses and local identifiers; fictional lab names are retained.
