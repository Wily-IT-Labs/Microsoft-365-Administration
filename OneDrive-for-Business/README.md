# OneDrive for Business – Administration, Security and Synchronization

## Overview
Hands-on Microsoft 365 Business Premium lab in a simulated WilyTech environment. The objective was to administer OneDrive, validate document permissions, recover deleted files, and configure Windows synchronization.

## Tools
- Microsoft 365 Admin Center
- OneDrive for Business (web and Windows sync client)
- Word for the web
- Windows 11 File Explorer
- Two test user accounts (Carlos and Ana)

## Procedures and results
| Task | Result |
|---|---|
| Storage limit | Configuration screen inspected; exact saved quota not independently verified |
| External sharing | Save confirmation observed; final selected policy not visible in confirmation |
| Folder and document creation | Verified |
| Review permission | Suggestions and review-only interface verified |
| View permission | Editing blocked in viewing mode |
| Access revocation | Access denied verified from recipient account |
| File recovery | Deleted document restored to Reports |
| Windows client setup | Business folders visible in File Explorer |
| Windows to cloud sync | Test text file appeared in web client |
| Cloud to Windows sync | Test folder appeared in File Explorer |
| Files On-Demand | Always available on this device status verified |

## Key skills
- Least-privilege file sharing and recipient-side access validation
- Recycle bin recovery and verification
- Bidirectional synchronization and Files On-Demand status interpretation
- Microsoft 365 end-user support and evidence-based troubleshooting

## Limitations
Offline opening was not tested by disconnecting the network. External guest access was not tested. The text file appeared with a duplicated .txt extension in the web client; this did not prevent synchronization. Test names and the fictional organization label are retained; visible full account identifiers and unrelated local folder names are masked in selected evidence.

## Evidence

### 01. Storage limit configuration

Storage limit configuration screen.

![Storage limit configuration](screenshots/01-storage-limit-configuration.png)

### 02. External sharing options

Available external sharing policies; the initial selection is shown.

![External sharing options](screenshots/02-external-sharing-options.png)

### 03. External sharing saved

Confirmation that the external sharing setting was saved.

![External sharing saved](screenshots/03-external-sharing-saved.png)

### 04. Folder organization

Business folders created in OneDrive.

![Folder organization](screenshots/04-folder-organization.png)

### 05. Financial report

Test Word document created.

![Financial report](screenshots/05-financial-report.png)

### 06. Review mode

Recipient suggests changes in Word review mode.

![Review mode](screenshots/06-review-mode.png)

### 07. Review access restrictions

Recipient can review or view, but must request editing access.

![Review access restrictions](screenshots/07-review-access-restrictions.png)

### 08. View permission selection

Read-only sharing selected for a second test document.

![View permission selection](screenshots/08-view-permission-selection.png)

### 09. Read only validation

Recipient cannot edit in viewing mode.

![Read only validation](screenshots/09-read-only-validation.png)

### 10. Access management

Access management screen showing no direct access.

![Access management](screenshots/10-access-management.png)

### 11. Access denied validation

Recipient receives an access denied message after revocation.

![Access denied validation](screenshots/11-access-denied-validation.png)

### 12. Deleted file

Test document appears in the recycle bin.

![Deleted file](screenshots/12-deleted-file.png)

### 13. Restore option

Restore action available for the deleted document.

![Restore option](screenshots/13-restore-option.png)

### 14. Restored file

Document appears again in its original Reports folder.

![Restored file](screenshots/14-restored-file.png)

### 15. Desktop client sign in

Business account sign-in screen.

![Desktop client sign in](screenshots/15-desktop-client-sign-in.png)

### 16. Desktop client folders

Cloud folders visible in Windows File Explorer.

![Desktop client folders](screenshots/16-desktop-client-folders.png)

### 17. Windows to cloud sync

Locally created text file appears in OneDrive web.

![Windows to cloud sync](screenshots/17-windows-to-cloud-sync.png)

### 18. Cloud folder creation

New test folder created through OneDrive web.

![Cloud folder creation](screenshots/18-cloud-folder-creation.png)

### 19. Cloud to Windows sync

Cloud-created folder appears in Windows File Explorer.

![Cloud to Windows sync](screenshots/19-cloud-to-windows-sync.png)

### 20. Files on demand option

Always keep on this device option available.

![Files on demand option](screenshots/20-files-on-demand-option.png)

### 21. Always available validation

Solid green check and always available status confirm pinning.

![Always available validation](screenshots/21-always-available-validation.png)
