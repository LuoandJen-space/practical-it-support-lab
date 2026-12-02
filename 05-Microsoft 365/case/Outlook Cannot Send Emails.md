# 06 — Microsoft 365 Troubleshooting Project

## Project Overview

This project is solve the issue of Outlook cannot send emails.
The purpose is to demonstrate:

- Level 1 troubleshooting skills
- Systematic problem investigation
- Microsoft 365 administration knowledge
- Incident documentation

**Environment:** Microsoft 365  
**Role:** IT Support Technician — Level 1  
**Case Type:** Simulated troubleshooting scenarios

---

# Case 01 — Outlook Cannot Send Emails

## 1. Incident Information

| Field | Details |
|---|---|
| Ticket ID | INC-2026-001 |
| Category | Microsoft 365 / Outlook |
| Priority | Medium |
| Reported By | Jessie Smith |
| Affected Users | 1 user |
| Affected Service | Outlook Desktop |
| Status | Resolved |
| Support Level | Level 1 |

## 2. Issue Description

The user reported that Outlook Desktop could receive emails but could not send new emails.

**User Statement:**

"I can receive emails, but my outgoing emails are stuck in the Outbox. I have tried sending them several times, but nothing happens."

## 3. Initial Assessment

The first step was to understand the scope and impact of the issue.

**Questions asked:**

1. When did the issue start?
2. Are you able to receive new emails?
3. Is anyone else experiencing the same issue?
4. Does the issue also occur when using Outlook on the Web?
5. Are you receiving any error messages?

**Information collected:**

- The issue started approximately 30 minutes ago.
- The user could receive emails.
- Only one user was affected.
- Outlook Desktop was the affected application.
- The user could access Microsoft 365 through a web browser.

**Initial Assessment:**

The issue appeared to be isolated to the user's Outlook Desktop client rather than a general Exchange Online service outage.

## 4. Troubleshooting Steps

### Step 1 — Check Outlook Connection Status

**Action:**

Checked the Outlook status bar and confirmed the connection state.

**Result:**

Outlook displayed "Working Offline".

**Finding:**

The Outlook client was configured to work offline, preventing outgoing emails from being sent.

### Step 2 — Check Work Offline Setting

**Action:**

1. Opened Outlook.
2. Selected the Send/Receive tab.
3. Checked the Work Offline setting.
4. Confirmed that Work Offline was enabled.

**Result:**

The Work Offline option was highlighted.

### Step 3 — Restore Online Connection

**Action:**

With the user's agreement, selected Work Offline to disable the setting.

Waited for Outlook to reconnect to Exchange Online.

**Result:**

The Outlook status bar displayed "Connected".

### Step 4 — Test Email Delivery

**Action:**

1. Checked the Outbox.
2. Sent a test email to an authorised test recipient.
3. Confirmed that the message appeared in Sent Items.
4. Asked the recipient to confirm receipt.

**Result:**

The test email was successfully delivered.

## 5. Root Cause

The Outlook Desktop client was in Working Offline mode.

This prevented the client from connecting to Exchange Online for normal mail submission.

## 6. Resolution

Disabled the Work Offline setting and restored the Outlook connection.

No account, licence, mailbox permission or server-side configuration changes were required.

## 7. Verification

| Verification Item | Result |
|---|---|
| Outlook Connection Status | Connected |
| Work Offline | Disabled |
| Outbox | Empty |
| Sent Items | Test email present |
| Recipient Confirmation | Email received |
| User Confirmation | Issue resolved |

## 8. Escalation Decision

**Escalation Required:** No

**Reason:**

The issue was isolated to the local Outlook client and was resolved using a basic troubleshooting procedure within Level 1 scope.

## 9. Final Ticket Notes

"Investigated the user's Outlook sending issue. Confirmed that Outlook was in Working Offline mode. Disabled the setting and verified that Outlook reconnected to Exchange Online. Sent a test email and confirmed successful delivery. The user confirmed that the issue was resolved. No escalation required."

**Final Status:** Resolved

---
