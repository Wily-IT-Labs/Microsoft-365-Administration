# Lab 04 — SharePoint Online | Part 02: Permissions and Recovery

## Overview
TechNova simulated enterprise environment — December 8, 2026.
This extension focuses on access validation, document version recovery and troubleshooting. It complements the previously published SharePoint administration lab.

## Objectives
- Create a private departmental team site and organize documents.
- Validate group-based permissions and test authorized and unauthorized access.
- Recover an earlier document version and troubleshoot a failed restoration.

## Environment
Microsoft 365 Business Premium, SharePoint Online, Word for the web, browser private sessions, administrator and standard test accounts.

## Implementation and evidence

| Step | Procedure and observed result | Evidence |
|---|---|---|
| 1 | Created the Finance team site. | [Active sites](Screenshots/01-finance-site-created.png) |
| 2 | Created Payroll, Invoices and Financial Reports folders. The site displayed Private group. | [Folders](Screenshots/02-finance-folders.png) |
| 3 | Verified Owners: Full Control; Members: Edit; Visitors: Read (no visitors assigned). | [Site permissions](Screenshots/03-site-permissions.png), [Advanced permissions](Screenshots/04-advanced-permissions.png) |
| 4 | Used Check Permissions: Carlos received Edit through Finance Members; Ana received None. | [Authorized](Screenshots/05-authorized-user-permissions.png), [Unauthorized](Screenshots/06-unauthorized-user-permissions.png) |
| 5 | Carlos created Monthly Report in Word for the web; Ana received a You need access message. | [Document](Screenshots/07-authorized-document-created.png), [Access denied](Screenshots/08-unauthorized-access-denied.png) |
| 6 | Modified the report using the administrator account; version 2.0 appeared alongside 1.0. | [Version history](Screenshots/09-version-history-before-restore.png) |
| 7 | Attempted to restore version 1.0; SharePoint reported that other people were working on the page. | [Error](Screenshots/10-restore-error.png) |
| 8 | Retried restoration after session-close, wait and refresh troubleshooting guidance. Version 3.0 appeared at 18.4 KB, matching version 1.0. | [Restored history](Screenshots/11-version-history-after-restore.png) |

## Troubleshooting incident
**Symptom:** Version restoration failed with “Other people are working on this page. Try again later.”

**Likely cause:** A temporary editing or coauthoring lock. The root cause was not independently confirmed.

**Troubleshooting guidance:** Close document tabs and private sessions, wait for the lock to clear, refresh the library and retry Restore on version 1.0. The subsequent screenshot confirms a new version 3.0. The learner confirmed that the test modification disappeared; no final document-content screenshot was supplied.

## Outcome
Authorized access and denied access were demonstrated. The earlier document version was recovered while preserving version history. Technical lab completed.

## Skills demonstrated
SharePoint administration, group-based access control, least privilege, permission diagnostics, document versioning, recovery and incident troubleshooting.

## Privacy
Screenshots contain simulated lab account names. Tenant addresses, account email identifiers and administrator display names were redacted where visible. No passwords are included.
