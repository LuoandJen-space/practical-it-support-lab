# 04 — Exchange Online

## 1. Overview

This document covers the fundamentals of Exchange Online and common email administration tasks in a Microsoft 365 environment.

The focus is on understanding mailboxes, email delivery, distribution groups, shared mailboxes, mailbox permissions, and basic email troubleshooting.

### Learning Objectives

- Understand the role of Exchange Online in Microsoft 365.
- Identify different mailbox types.
- Understand basic email delivery and mail flow.
- Understand Distribution Groups and their purpose.
- Understand Shared Mailboxes and delegated permissions.
- Use Message Trace to investigate email delivery issues.
- Document and escalate Exchange Online incidents.

---

## 2. Understanding Exchange Online

Exchange Online is Microsoft's cloud-based email and calendaring service.

It provides:

- Email hosting and delivery.
- Mailbox storage.
- Calendars and contacts.
- Shared mailbox functionality.
- Distribution groups.
- Mail flow management.
- Email delivery investigation.

### Exchange Online vs Outlook

| Component | Purpose |
|---|---|
| Exchange Online | Cloud email service that hosts mailboxes |
| Outlook Desktop | Local email client used to access mailboxes |
| Outlook on the Web | Browser-based interface for accessing mailboxes |
| Exchange Admin Center (EAC) | Administration portal for Exchange Online |

### Important distinction

Outlook is the client application, while Exchange Online provides the mailbox and email service.

If Outlook Desktop cannot connect, Exchange Online may still be working normally.

A comparison with Outlook on the Web can help isolate the issue.

---

## 3. Mailbox Fundamentals

A mailbox is a storage location associated with an Exchange recipient.

It can contain:

- Emails and folders.
- Calendar items.
- Contacts.
- Tasks.
- Other mailbox-related information.

### Common mailbox types

| Mailbox Type | Purpose | Example |
|---|---|---|
| User Mailbox | Personal mailbox assigned to an individual user | jessie@company.com |
| Shared Mailbox | Mailbox accessed by multiple authorised users | support@company.com |
| Room Mailbox | Manages room booking and availability | meetingroom1@company.com |
| Equipment Mailbox | Manages bookable equipment | projector@company.com |

### User Mailbox

A User Mailbox is associated with an individual user.

Typical uses:

- Sending and receiving personal work emails.
- Managing calendar appointments.
- Storing contacts and tasks.

### Shared Mailbox

A Shared Mailbox allows multiple authorised users to access a common mailbox.

Typical uses:

- Customer Support.
- HR enquiries.
- Finance enquiries.
- General company enquiries.

Example:

`support@company.com`

Multiple support staff may need access to this mailbox to manage customer enquiries.

### Important distinction

A Shared Mailbox is not designed for direct sign-in using its own account credentials.

Users should access it through their authorised individual accounts and delegated permissions.

---

## 4. Email and Mail Flow

Email delivery involves multiple stages between the sender and recipient.

### Basic email flow

```text
Sender
   |
   v
Outlook / Outlook on the Web
   |
   v
Exchange Online
   |
   v
Mail Flow Processing
   |
   v
Recipient Mailbox
   |
   v
Recipient accesses the email
```

### Common email delivery problems

| Problem | Possible Cause |
|---|---|
| Email not sent | Outlook connection, authentication or client issue |
| Email stuck in Outbox | Client-side sending or connection issue |
| Email rejected | Recipient address, policy or delivery restriction |
| Email delayed | Service processing or transport issue |
| Email delivered to Junk | Spam filtering or mail flow configuration |
| Recipient cannot find email | Incorrect folder, Inbox Rules or delivery issue |

### Non-Delivery Report (NDR)

An NDR is an automated notification indicating that an email could not be delivered or processed as expected.

When investigating an NDR, collect:

- Sender email address.
- Recipient email address.
- Approximate sending time.
- Email subject.
- NDR error code.
- Full error description.

Do not assume every failed email is caused by Outlook. The issue may occur during Exchange Online mail flow processing.

---

## 5. Distribution Groups

A Distribution Group is used to send one email to multiple recipients through a single group email address.

### Example

A company has a group:

`it-support@company.com`

Members:

- Jessie
- Daniel
- Sarah
- Michael

When someone sends an email to the group address, Exchange Online distributes the message to its members.

### Common uses

- Department-wide announcements.
- IT support communications.
- Team notifications.
- Company-wide information distribution.

### Distribution Group vs Shared Mailbox

| Feature | Distribution Group | Shared Mailbox |
|---|---|---|
| Main purpose | Distribute emails to members | Provide a shared mailbox |
| Has a shared inbox | No | Yes |
| Stores a common set of emails | No | Yes |
| Multiple recipients receive group emails | Yes | Users access the same mailbox |
| Can have delegated sending permissions | Yes, where configured | Yes |

### Important concepts

**Group Membership**

Determines which recipients receive messages sent to the group.

**Group Owner**

Responsible for managing the group, subject to organisational permissions.

**Delivery Management**

Controls who is allowed to send messages to the Distribution Group.

**Message Moderation**

Can require approval before messages are distributed to group members.

### Troubleshooting: User does not receive an email sent to a Distribution Group

1. Confirm the group email address.
2. Check whether the user is a current group member.
3. Check whether the sender is allowed to send to the group.
4. Check whether moderation or delivery restrictions apply.
5. Use Message Trace to investigate message processing.
6. Check whether the message was delivered to the expected recipient.

### Important distinction

A Distribution Group is designed for email distribution. It is not a shared inbox for users to manage and reply to messages together.

---

## 6. Shared Mailbox Permissions

Shared Mailbox permissions control what an authorised user can do with the mailbox.

There are three important permission types.

### 6.1 Full Access

Allows a user to:

- Open the Shared Mailbox.
- Read and view emails.
- Create and modify mailbox items.
- Manage mailbox content.

**Important:** Full Access alone does not allow the user to send emails from the Shared Mailbox.

### 6.2 Send As

Allows a user to send an email as the Shared Mailbox.

Example:

Shared Mailbox:

`support@company.com`

User sends an email.

Recipient sees:

`From: support@company.com`

The recipient does not see that the message was sent by an individual delegate.

### 6.3 Send on Behalf

Allows a user to send an email on behalf of the Shared Mailbox.

Example:

`Jessie on behalf of support@company.com`

The recipient can see that Jessie sent the message on behalf of the support mailbox.

### Permission comparison

| Permission | Open Mailbox | Read Emails | Send Emails |
|---|---|---|---|
| Full Access | Yes | Yes | No, not by itself |
| Send As | No, not by itself | No | Yes |
| Send on Behalf | No, not by itself | No | Yes |

### Important rule

Full Access is not the same as Send As.

If a user needs to open a Shared Mailbox and send emails from it, they generally need:

- Full Access
- Send As

Alternatively, they may need Full Access and Send on Behalf, depending on the organisation's requirements.

### Troubleshooting: User can open a Shared Mailbox but cannot send emails

1. Confirm that the user can access the Shared Mailbox.
2. Check whether Full Access is assigned.
3. Check whether Send As or Send on Behalf is assigned.
4. Confirm that the correct permission matches the user's requirement.
5. Check whether the user is selecting the correct From address in Outlook.
6. Allow time for permission changes to take effect.
7. Test sending a message.
8. Escalate if the permission configuration is incorrect or requires administrator approval.

---

## 7. Message Trace

Message Trace is an Exchange Online tool used to investigate email delivery.

It helps administrators determine whether a message was:

- Received by Exchange Online.
- Sent by the service.
- Delivered to a mailbox.
- Rejected or failed.
- Delayed.
- Expanded to Distribution Group recipients.

### When should Message Trace be used?

Use Message Trace when:

- A recipient reports that an email was not received.
- A sender reports that an email was not delivered.
- Emails are delayed.
- A Distribution Group email is not reaching expected members.
- An administrator needs to investigate mail flow.

### Information required before running Message Trace

Collect:

1. Sender email address.
2. Recipient email address.
3. Approximate date and time.
4. Email subject, if available.
5. Message ID, if available.
6. Relevant NDR or error details.

### How to access Message Trace

In Exchange Admin Center:

1. Open Exchange Admin Center.
2. Navigate to Mail Flow.
3. Select Message Trace.
4. Enter the search criteria.
5. Run the trace.
6. Review the results.
7. Open the relevant message details to investigate events.

### Common Message Trace Events

| Event | Meaning |
|---|---|
| Receive | Exchange Online received the message |
| Send | Exchange Online sent the message |
| Deliver | The message was delivered to a mailbox |
| Expand | A Distribution Group was expanded into individual recipients |
| Fail | Message delivery failed |
| Defer | Message delivery was postponed and may be retried |
| Transfer | Recipients were moved to another processing path |

### Important distinction: Expand vs Deliver

Expand does not mean that the email has been delivered.

It means Exchange Online expanded a Distribution Group into its individual recipients.

You should continue investigating the individual recipient's delivery status.

### Important distinction: Delivered vs Read

Deliver means that the message was delivered to the mailbox.

It does not prove that the recipient opened or read the email.

---

## 8. Common Exchange Online Troubleshooting Scenarios

### Scenario 1 — User Cannot Access Their Mailbox

**User report:**

> I cannot access my work mailbox.

**Possible causes:**

- Incorrect account.
- Mailbox does not exist.
- Mailbox configuration issue.
- Missing Exchange Online licence or service plan.
- Exchange Online service incident.

**Troubleshooting steps:**

1. Confirm the user's identity and email address.
2. Confirm whether the user can sign in to Microsoft 365.
3. Compare Outlook Desktop with Outlook on the Web.
4. Check whether the mailbox exists in Exchange Admin Center.
5. If necessary, check the user's Exchange Online licence and service plan.
6. Check Microsoft 365 Service Health.
7. Escalate unresolved mailbox provisioning or configuration issues.

**Verification:**

Confirm that the user can access the correct mailbox.

---

### Scenario 2 — User Cannot Send Emails from a Shared Mailbox

**User report:**

> I can open the shared mailbox, but I cannot send emails from it.

**Possible causes:**

- Full Access is assigned, but Send As is missing.
- Send on Behalf is not configured.
- Incorrect From address.
- Permission changes have not taken effect.
- Mail flow or client issue.

**Troubleshooting steps:**

1. Confirm that the user can open the Shared Mailbox.
2. Check Full Access permissions.
3. Check Send As or Send on Behalf permissions.
4. Confirm the required sending method with the mailbox owner.
5. Check the From address in Outlook.
6. Test sending a message.
7. Escalate if permission changes are required.

**Verification:**

Confirm that the test message is sent using the correct shared mailbox identity.

---

### Scenario 3 — Recipient Does Not Receive an Email

**User report:**

> The sender says the email was sent, but I never received it.

**Possible causes:**

- Incorrect recipient address.
- Message delivery failure.
- Junk Email filtering.
- Inbox Rules.
- Distribution Group membership issue.
- Mail flow restrictions.
- Delayed delivery.

**Troubleshooting steps:**

1. Collect sender, recipient, subject and approximate sending time.
2. Ask the sender whether an NDR was received.
3. Check Junk Email and other mailbox folders.
4. Check Inbox Rules.
5. Run Message Trace.
6. Review the message events and final status.
7. If the event is Expand, investigate the individual recipients.
8. Escalate unresolved delivery failures.

**Verification:**

Confirm the message is delivered to the intended mailbox.

---

### Scenario 4 — User Does Not Receive Distribution Group Emails

**User report:**

> I am a member of the department group, but I do not receive group emails.

**Possible causes:**

- User is not actually a group member.
- Group membership has not updated.
- Sender is not authorised.
- Message moderation is enabled.
- Message delivery failed.

**Troubleshooting steps:**

1. Confirm the Distribution Group address.
2. Check the user's membership.
3. Check group delivery restrictions.
4. Check moderation settings.
5. Run Message Trace.
6. Review Expand and subsequent delivery events.
7. Escalate if the group configuration needs to be changed.

**Verification:**

Send an authorised test message and confirm that the user receives it.

---

## 9. Escalation Criteria

Escalate the incident when:

- The mailbox cannot be provisioned or configured correctly.
- Mail flow rules require administrator investigation.
- Message Trace indicates an unresolved delivery failure.
- Shared Mailbox permissions require changes outside your authority.
- Distribution Group configuration affects multiple users.
- Multiple users are affected by an Exchange Online service issue.
- The issue remains unresolved after the authorised troubleshooting steps.

### Information to include when escalating

- Affected user or mailbox.
- Sender and recipient addresses.
- Date and time of the issue.
- Email subject and Message ID, if available.
- NDR or error message.
- Message Trace results.
- Permissions checked.
- Troubleshooting actions and results.
- Business impact.

---

## 10. Key Technical Knowledge

| Concept | What I should understand |
|---|---|
| Exchange Online | Cloud-based email and calendaring service |
| User Mailbox | Individual user's mailbox |
| Shared Mailbox | Mailbox accessed by multiple authorised users |
| Distribution Group | Distributes email to group members |
| Full Access | Allows a delegate to access and manage mailbox contents |
| Send As | Allows a delegate to send as the mailbox |
| Send on Behalf | Allows a delegate to send on behalf of the mailbox |
| Message Trace | Investigates email delivery |
| Receive | Exchange Online received the message |
| Expand | Distribution Group membership was expanded |
| Deliver | Message was delivered to a mailbox |
| Fail | Message delivery failed |
| Defer | Delivery was postponed |

---

## 11. Learning Evidence and Limitations

This document represents structured learning and troubleshooting practice for Exchange Online.

Evidence should be labelled according to how it was obtained:

- **Completed Lab:** A check was actually performed and its result was recorded.
- **Simulated Scenario:** A scenario was analysed without access to a live Exchange Online tenant.
- **Knowledge Review:** Technical concepts and procedures were studied.

Do not describe simulated troubleshooting as production support experience.

---

## References

- Microsoft Learn — [Shared mailboxes in Exchange Online](https://learn.microsoft.com/en-us/exchange/collaboration-exo/shared-mailboxes)
- Microsoft Learn — [Manage permissions for recipients](https://learn.microsoft.com/en-us/exchange/recipients/mailbox-permissions)
- Microsoft Learn — [Create and manage distribution groups](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-distribution-groups/manage-distribution-groups)
- Microsoft Learn — [Message Trace in Exchange Online](https://learn.microsoft.com/en-us/exchange/monitoring/trace-an-email-message/message-trace-modern-eac)
- Microsoft Learn — [Manage user mailboxes](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-user-mailboxes/manage-user-mailboxes)
