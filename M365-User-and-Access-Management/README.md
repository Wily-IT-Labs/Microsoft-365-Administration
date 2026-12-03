# Microsoft 365 — User and Access Management

## Overview
Hands-on administration lab in a Microsoft 365 Business Premium test tenant. The objective was to manage user access, application entitlements, group membership, authentication and delegated administrative permissions.

## Environment
- Microsoft 365 Admin Center
- Microsoft Entra ID-backed cloud identities
- Microsoft 365 Business Premium trial
- Browser-based user and administrator sessions
- Test accounts: Carlos and Ana

## Implementation and validation

### 1. License and application management
Reviewed the user license and application settings. Tested Microsoft Forms access before and after enabling the service. The screenshots show the initial access denial and subsequent Forms interface.

### 2. Group management
Created a private Microsoft 365 group (HR Department), added members, created the SG-HR-Users security group and added Carlos. Left administrative role assignment disabled for the security group. Group creation alone does not grant access to every resource.

### 3. Password reset and authentication
Reset Carlos's password, observed the required password change and Microsoft Authenticator registration prompt, and verified access to the Microsoft 365 application launcher. No passwords or MFA secrets are included.

### 4. Account access control
Blocked Carlos from signing in, observed the authentication request and locked-account message, then unblocked the account and verified access to the application launcher again.

### 5. Delegated administration and least privilege
Assigned the Helpdesk Administrator role to Carlos. Verified access to the Admin Center and successfully reset Ana's password. Attempted to manage Ana's administrative roles and observed the permission denial. Removed the Helpdesk Administrator role and verified that Carlos could no longer access the Admin Center.

## Results
| Test | Result |
|---|---|
| Forms access before and after service change | Denied / restored |
| Microsoft 365 and security group membership | Configured |
| Password reset and required change prompt | Observed |
| Account block and unblock | Verified |
| Helpdesk delegated password reset | Successful |
| Unauthorized administrative role change | Denied |
| Administrative access after role removal | Denied |

## Skills demonstrated
Microsoft 365 administration, license and service management, group membership, password resets, MFA registration workflow, RBAC, least privilege, access revocation and functional validation.

## Evidence
Screenshots are ordered chronologically. A transient redirect error was excluded from the main evidence sequence. Redactions were applied to selected account and tenant identifiers; review all images before public publication. No production environment was used.

### License and application management

**01 Active Users**

![active users](screenshots/01-active-users.png)

**02 License Overview**

![license overview](screenshots/02-license-overview.png)

**03 App Settings**

![app settings](screenshots/03-app-settings.png)

**04 App Selection**

![app selection](screenshots/04-app-selection.png)

**05 License Saved**

![license saved](screenshots/05-license-saved.png)

**06 Forms Access Denied**

![forms access denied](screenshots/06-forms-access-denied.png)

**07 Forms Access Restored**

![forms access restored](screenshots/07-forms-access-restored.png)

### Microsoft 365 and security groups

**08 Groups Overview**

![groups overview](screenshots/08-groups-overview.png)

**09 Hr Group Created**

![hr group created](screenshots/09-hr-group-created.png)

**10 Hr Initial Members**

![hr initial members](screenshots/10-hr-initial-members.png)

**11 Hr Members**

![hr members](screenshots/11-hr-members.png)

**12 Security Group Basics**

![security group basics](screenshots/12-security-group-basics.png)

**13 Security Group Settings**

![security group settings](screenshots/13-security-group-settings.png)

**14 Security Group Created**

![security group created](screenshots/14-security-group-created.png)

**15 Security Group Members**

![security group members](screenshots/15-security-group-members.png)

### Password reset and authentication

**16 Password Reset**

![password reset](screenshots/16-password-reset.png)

**17 Password Change Required**

![password change required](screenshots/17-password-change-required.png)

**18 Authenticator Registration**

![authenticator registration](screenshots/18-authenticator-registration.png)

**19 User Portal**

![user portal](screenshots/19-user-portal.png)

### Block and restore sign-in

**20 Sign In Blocked**

![sign in blocked](screenshots/20-sign-in-blocked.png)

**21 Authentication Required**

![authentication required](screenshots/21-authentication-required.png)

**22 Blocked Account**

![blocked account](screenshots/22-blocked-account.png)

**23 Sign In Unblocked**

![sign in unblocked](screenshots/23-sign-in-unblocked.png)

**24 User Portal Restored**

![user portal restored](screenshots/24-user-portal-restored.png)

### Administrative role management

**25 Initial Admin Role**

![initial admin role](screenshots/25-initial-admin-role.png)

**26 Helpdesk Role Assigned**

![helpdesk role assigned](screenshots/26-helpdesk-role-assigned.png)

**27 Helpdesk Dashboard**

![helpdesk dashboard](screenshots/27-helpdesk-dashboard.png)

**28 Delegated Password Reset**

![delegated password reset](screenshots/28-delegated-password-reset.png)

**29 Role Change Denied**

![role change denied](screenshots/29-role-change-denied.png)

**30 Helpdesk Admin Role Removed**

![helpdesk admin role removed](screenshots/30-helpdesk-admin-role-removed.png)

**31 Admin Access Denied After Role Removal**

![admin access denied after role removal](screenshots/31-admin-access-denied-after-role-removal.png)
