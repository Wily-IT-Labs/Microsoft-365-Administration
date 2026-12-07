# Exchange Online Administration

## Overview
Hands-on Microsoft 365 lab for a simulated WilyTech enterprise. The objective was to administer email recipients, delegated access, mail forwarding, distribution lists, and troubleshoot delivery using Exchange Online.

**Environment:** Microsoft 365 Business Premium lab tenant, Exchange admin center, Outlook on the web. Test accounts and messages only.

## Implementation and validation

| Objective | Implementation / observed result |
|---|---|
| Email alias | Sent an alias validation message; message trace confirmed delivery to the intended mailbox. |
| Shared mailbox | Created an IT Support mailbox and added two delegates. A simulated password-reset request arrived in the shared inbox. |
| Full Access | Verified two delegates were assigned; opened the shared mailbox in Outlook. |
| Send As | Verified two delegates were assigned; the recipient received a reply displaying IT Support as sender. |
| Email forwarding | Configured internal forwarding and confirmed the test message appeared in both the original recipient and forwarding destination inboxes. Forwarding was subsequently disabled, as reported during the lab. |
| Distribution group | Created HR Distribution Group with one owner and two members; both individual inboxes received the test message. |
| Message trace | Searched by sender, recipient and date range; found the alias test with Delivered status and confirmed Inbox delivery. |

## Troubleshooting scenario
A simulated employee reports a missing email. In Exchange admin center, navigate to Mail flow > Message trace, start a trace, specify sender and recipient, select the relevant time range, and search. Open the matching result and review message events.

The observed events were Receive, Submit and Deliver. Exchange reported delivery to the recipient's Inbox at 17:44:55 UTC on December 7, 2026. If the employee still cannot locate the message, investigate mailbox rules, deleted items, junk mail and other folders. Delivery does not establish that a message was read.

## Security considerations
- Grant Full Access and Send As only to authorized delegates; these are separate permissions.
- Avoid unnecessary automatic forwarding, particularly to external recipients.
- Verify identity before performing password resets; the test reply did not perform an actual reset.
- Screenshots are selected lab evidence with account-address areas masked where identified. Review before public publication.

## Evidence

### Members Added

![01-members-added](screenshots/01-members-added.png)

### Send As Delegation

![02-send-as-delegation](screenshots/02-send-as-delegation.png)

### Full Access Delegation

![03-full-access-delegation](screenshots/03-full-access-delegation.png)

### Shared Mailbox Receives Request

![04-shared-mailbox-receives-request](screenshots/04-shared-mailbox-receives-request.png)

### Shared Mailbox Reply

![05-shared-mailbox-reply](screenshots/05-shared-mailbox-reply.png)

### Forwarding Settings Saved

![06-forwarding-settings-saved](screenshots/06-forwarding-settings-saved.png)

### Forwarding Original Recipient

![07-forwarding-original-recipient](screenshots/07-forwarding-original-recipient.png)

### Forwarding Destination

![08-forwarding-destination](screenshots/08-forwarding-destination.png)

### Distribution Group Created

![09-distribution-group-created](screenshots/09-distribution-group-created.png)

### Distribution Group Members

![10-distribution-group-members](screenshots/10-distribution-group-members.png)

### Distribution Delivery Member One

![11-distribution-delivery-member-one](screenshots/11-distribution-delivery-member-one.png)

### Distribution Delivery Member Two

![12-distribution-delivery-member-two](screenshots/12-distribution-delivery-member-two.png)

### Message Trace Result

![13-message-trace-result](screenshots/13-message-trace-result.png)

### Message Delivery Status

![14-message-delivery-status](screenshots/14-message-delivery-status.png)

### Message Events

![15-message-events](screenshots/15-message-events.png)

## Skills demonstrated
Exchange Online administration, mailbox delegation, email routing, distribution groups, message tracing, and IT support troubleshooting.
