# Microsoft Teams Administration

## Overview
Hands-on Microsoft 365 lab simulating a private Finance department workspace. The lab demonstrates team administration, channel-level access, end-user communication, document co-authoring, and SharePoint integration.

## Environment
- Microsoft 365 Business Premium lab tenant
- Microsoft Teams admin center, Teams web, Word for the web, SharePoint Online
- Windows 11 client
- Lab identities: Carlos Martinez (owner) and Ana Garcia (member)

## Implementation
1. Created the private **WilyTech - Finance** team and assigned Carlos as owner.
2. Added Ana as a team member.
3. Configured **Daily Operations** as a standard channel alongside General, and **Confidential Reports** as a private channel with Carlos as its sole listed member.
4. Compared channel visibility from both user sessions. Carlos could see the private channel; Ana could see the standard channels only.
5. Tested channel communication by publishing a Finance update as Ana and an acknowledgment as Carlos.
6. Created a Word document in Daily Operations and renamed it `Finance-Quarterly-Report.docx`.
7. Opened and edited the document as Ana while Carlos was present in the document, demonstrating co-authoring without individual file sharing.
8. Used **Open in SharePoint** from Teams as Ana and verified that the same named file appeared in the Daily Operations folder of the Finance site.

## Access validation
| Resource | Carlos | Ana |
| --- | --- | --- |
| Finance team | Owner | Member |
| General / Daily Operations | Visible | Visible |
| Confidential Reports | Visible | Not listed |
| Shared Word document | Created | Opened and edited |

Private-channel visibility was validated in the Teams interface; a direct URL denial test was not performed.

## Troubleshooting
- **Symptom:** The Shared tab displayed `This item might not exist or is no longer available`.
- **Observation:** The team and channel were accessible, but the document library initially failed to load.
- **Outcome:** The library subsequently became available and document creation succeeded.
- **Possible cause:** Delayed SharePoint resource provisioning. The root cause and exact corrective action were not confirmed; no permission change is claimed.

## Key takeaways
Microsoft 365 group membership supports access to associated team resources. Standard channels use the parent team's SharePoint document library, while private channels have separate membership and a dedicated SharePoint site. Teams and SharePoint expose the same underlying standard-channel files rather than requiring duplicate copies.

## Evidence
Selected screenshots are ordered by workflow. Tenant identifiers and administrator display names are masked where visible; simulated user names are retained to demonstrate role-based testing.

### 01 Private Team Created
Private Finance team listed as active.

![Private Finance team listed as active.](screenshots/01-private-team-created.png)

### 02 Add Team Member
Ana selected for team membership.

![Ana selected for team membership.](screenshots/02-add-team-member.png)

### 03 Team Membership
Private team with two members.

![Private team with two members.](screenshots/03-team-membership.png)

### 04 Standard And Private Channels
Standard and private channel types.

![Standard and private channel types.](screenshots/04-standard-and-private-channels.png)

### 05 Private Channel Owner
Carlos is the only listed private-channel member and owner.

![Carlos is the only listed private-channel member and owner.](screenshots/05-private-channel-owner.png)

### 06 Owner Channel Visibility
Owner can see Confidential Reports.

![Owner can see Confidential Reports.](screenshots/06-owner-channel-visibility.png)

### 07 Member Channel Visibility
Ana sees standard channels but not the private channel.

![Ana sees standard channels but not the private channel.](screenshots/07-member-channel-visibility.png)

### 08 Member Channel Post
Ana publishes a Finance update.

![Ana publishes a Finance update.](screenshots/08-member-channel-post.png)

### 09 Owner Channel Post
Carlos acknowledges the update.

![Carlos acknowledges the update.](screenshots/09-owner-channel-post.png)

### 10 Shared Library Error
Shared library initially displays an unavailable-item error.

![Shared library initially displays an unavailable-item error.](screenshots/10-shared-library-error.png)

### 11 Shared Library Available
Shared library loads and offers document creation.

![Shared library loads and offers document creation.](screenshots/11-shared-library-available.png)

### 12 Document Created
Carlos creates a Word document.

![Carlos creates a Word document.](screenshots/12-document-created.png)

### 13 Real Time Coauthoring
Ana edits the document while Carlos is present.

![Ana edits the document while Carlos is present.](screenshots/13-real-time-coauthoring.png)

### 14 Open In Sharepoint
Open in SharePoint command available from Teams.

![Open in SharePoint command available from Teams.](screenshots/14-open-in-sharepoint.png)

### 15 Sharepoint File Validation
Ana sees the same document in the SharePoint channel folder.

![Ana sees the same document in the SharePoint channel folder.](screenshots/15-sharepoint-file-validation.png)

