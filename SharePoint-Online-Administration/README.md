# SharePoint Online Administration — WilyTech

## Overview
Hands-on Microsoft 365 Business Premium lab simulating document management and access administration for a fictional Human Resources department. The lab uses SharePoint Online, Word for the web and OneDrive for Business with an administrator account and a test HR member account.

## Objectives and results

| Objective | Result |
|---|---|
| Create HR communication site and document library | Passed |
| Organize departmental folders and documents | Passed |
| Validate member access and document editing | Passed |
| Break folder permission inheritance | Passed |
| Change member permissions from Edit to Read | Passed |
| Verify effective permissions and restricted editing | Passed |
| Inspect document version history | Passed |
| Restore a previous document version | Pending — service error |
| Recover a deleted document from the recycle bin | Passed |
| Add SharePoint folder shortcut to OneDrive | Passed |
| Validate changes across OneDrive and SharePoint | Passed |

## Environment and structure

```text
WilyTech - Human Resources (Communication site)
└── HR Corporate Documents
    ├── Company Policies
    │   ├── WilyTech - IT Security Policy.docx
    │   └── Version History Test.docx
    ├── Employee Onboarding
    └── Employee Records
```

## Implementation

1. Created the HR site and a dedicated document library; organized three departmental folders.
2. Created an IT security policy document and validated access and editing using a test HR member. The member added a review statement in Word for the web.
3. Inspected inherited permissions on Company Policies, stopped inheritance, and changed the Members group from Edit to Read while retaining Owners and Visitors permissions.
4. Used Check Permissions to verify the test member's effective Read access through the HR Members group. Reopened the document as the member and confirmed viewing mode and inability to edit.
5. Inspected document version history, including version numbers, modification dates and authors. Created a separate test document to investigate a version restoration error.
6. Deleted Version History Test.docx, located it in the SharePoint recycle bin, restored it and verified its return to the original folder.
7. Added a shortcut to Company Policies in OneDrive My files, opened the folder and confirmed both documents were accessible.
8. Edited the test document through OneDrive and reopened it through SharePoint. Confirmed the added sentence was present, demonstrating access to the same underlying document rather than a separate copy.

## Folder permissions

| SharePoint group | Before | After |
|---|---|---|
| HR Owners | Full Control | Full Control |
| HR Members | Edit | Read |
| HR Visitors | Read | Read |

These changes apply to Company Policies and items inheriting its permissions, not automatically to every folder in the site. The test member's effective Read permission was verified separately.

## Troubleshooting — version restoration

**Symptom:** SharePoint displayed “Sorry, something went wrong” and “Other people are working on this page. Try again later.” when attempting the version operation.

**Actions:** Retried after closing document sessions, investigated checkout, and reproduced the issue with a separate test document.

**Result:** Version history remained visible, but restoring an earlier version was not successfully validated. A collaboration lock is a possible explanation, not a confirmed root cause. Recycle bin recovery was independently successful and must not be confused with version restoration.

## Skills demonstrated

- SharePoint site and document library administration
- Microsoft 365 document collaboration
- Group-based access control and least privilege
- Permission inheritance and effective permission verification
- Version history inspection and troubleshooting
- Deleted-file recovery
- OneDrive shortcut integration and cross-platform validation

## Screenshot evidence

| No. | Evidence |
|---|---|
| 01 | [Site Type Selection](screenshots/01-site-type-selection.png) |
| 02 | [Hr Site Home](screenshots/02-hr-site-home.png) |
| 03 | [Document Library Creation](screenshots/03-document-library-creation.png) |
| 04 | [Hr Document Library](screenshots/04-hr-document-library.png) |
| 05 | [Department Folder Structure](screenshots/05-department-folder-structure.png) |
| 06 | [Security Policy Document](screenshots/06-security-policy-document.png) |
| 07 | [Member Document Access](screenshots/07-member-document-access.png) |
| 08 | [Security Policy Opened In Word](screenshots/08-security-policy-opened-in-word.png) |
| 09 | [Member Document Edit](screenshots/09-member-document-edit.png) |
| 10 | [Manage Folder Access](screenshots/10-manage-folder-access.png) |
| 11 | [Inherited Permissions](screenshots/11-inherited-permissions.png) |
| 12 | [Unique Permissions](screenshots/12-unique-permissions.png) |
| 13 | [Read Only Group Permissions](screenshots/13-read-only-group-permissions.png) |
| 14 | [Effective Permissions Check](screenshots/14-effective-permissions-check.png) |
| 15 | [Member Viewing Mode](screenshots/15-member-viewing-mode.png) |
| 16 | [Editing Restriction Message](screenshots/16-editing-restriction-message.png) |
| 17 | [Document Version History](screenshots/17-document-version-history.png) |
| 18 | [Version Restore Error](screenshots/18-version-restore-error.png) |
| 19 | [Test Document Version History](screenshots/19-test-document-version-history.png) |
| 20 | [Deleted File In Recycle Bin](screenshots/20-deleted-file-in-recycle-bin.png) |
| 21 | [Restored File In Library](screenshots/21-restored-file-in-library.png) |
| 22 | [Onedrive Shortcut Created](screenshots/22-onedrive-shortcut-created.png) |
| 23 | [Sharepoint Files In Onedrive](screenshots/23-sharepoint-files-in-onedrive.png) |
| 24 | [Cross Platform Change Validation](screenshots/24-cross-platform-change-validation.png) |

## Conclusion
The core document administration, access control, file recovery and OneDrive integration objectives were validated. Previous-version restoration remains an open troubleshooting item. This is a simulated training environment, not a production deployment.
