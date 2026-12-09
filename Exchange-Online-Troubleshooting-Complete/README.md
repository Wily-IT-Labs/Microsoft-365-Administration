# Microsoft 365 — Exchange Online Troubleshooting

## Objective
Simulate account-access incidents, service-plan dependency errors, mailbox recovery, and password reset in a Microsoft 365 Business Premium lab.

## Environment
Microsoft 365 admin center and Outlook on the web; two lab users, Ana and Carlos.

## Procedure and evidence

### 1. Block Sign In
Block Ana’s sign-in and confirm the administrative change.

![block-sign-in](screenshots/01-block-sign-in.png)

### 2. Blocked Account Error
Verify the account-locked message from the user perspective.

![blocked-account-error](screenshots/02-blocked-account-error.png)

### 3. Unblock Sign In
Unblock Ana; the portal warns that access may take up to 15 minutes to return.

![unblock-sign-in](screenshots/03-unblock-sign-in.png)

### 4. Outlook 401 Error
Observe an Outlook startup error (HTTP 401) after the access change; the precise cause is not established.

![outlook-401-error](screenshots/04-outlook-401-error.png)

### 5. Ana Mailbox Recovered
Verify that Ana can access Outlook again.

![ana-mailbox-recovered](screenshots/05-ana-mailbox-recovered.png)

### 6. Business Premium License
Review Carlos’s assigned Business Premium license.

![business-premium-license](screenshots/06-business-premium-license.png)

### 7. Exchange Plan Disabled
Attempt to disable Exchange Online Plan 1 while dependent services remain selected.

![exchange-plan-disabled](screenshots/07-exchange-plan-disabled.png)

### 8. Carlos Mailbox Before Change
Observe Carlos’s Outlook mailbox during the licensing exercise.

![carlos-mailbox-before-change](screenshots/08-carlos-mailbox-before-change.png)

### 9. License Dependency Error
Identify the dependency error: Exchange Online Archiving requires Exchange Online Plan 1.

![license-dependency-error](screenshots/09-license-dependency-error.png)

### 10. License Changes Saved
Confirm that the admin center saved a subsequent licensing change.

![license-changes-saved](screenshots/10-license-changes-saved.png)

### 11. Mailbox License Error
Observe HTTP 500 and OwaUserHasNoMailboxAndNoLicenseAssignedException.

![mailbox-license-error](screenshots/11-mailbox-license-error.png)

### 12. Carlos Mailbox Restored
Verify that Carlos can access his mailbox again.

![carlos-mailbox-restored](screenshots/12-carlos-mailbox-restored.png)

### 13. Test Email Delivered
Verify receipt of Carlos’s test email in Ana’s inbox after the licensing issue.

![test-email-delivered](screenshots/13-test-email-delivered.png)

### 14. Admin Password Reset
Configure a password reset for Ana with a mandatory password change at next sign-in.

![admin-password-reset](screenshots/14-admin-password-reset.png)

### 15. Mandatory Password Change
Verify the user is prompted to update the password.

![mandatory-password-change](screenshots/15-mandatory-password-change.png)

### 16. Final Outlook Access
Verify final access to Ana’s Outlook inbox.

![final-outlook-access](screenshots/16-final-outlook-access.png)

## Results
Account access was restored, the Exchange service-plan dependency was identified, mailbox access returned, a test email was received, and the password-change workflow was validated. The screenshots do not show every intermediate license toggle or establish the cause of the HTTP 401 error.

## Skills
Microsoft 365 administration, account recovery, Exchange Online licensing, service dependencies, Outlook troubleshooting, mail-flow validation, password reset.

## Privacy
Selected areas are masked. Lab names remain visible; review all images before publishing.
