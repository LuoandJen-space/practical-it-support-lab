# 06 — Microsoft 365 Troubleshooting Project

## Project Overview

This document is prepose for escalation level 2 support example

The purpose is to demonstrate:

- Level 1 troubleshooting skills
- Systematic problem investigation
- Microsoft 365 administration knowledge
- Incident documentation
- Escalation and communication procedures

**Environment:** Microsoft 365  
**Role:** IT Support Technician — Level 1  
**Case Type:** Simulated troubleshooting scenarios

# Case 02 — Multiple Users Cannot Send Emails

## 1. Incident Information

| Field | Details |
|---|---|
| Ticket ID | INC-2026-002 |
| Category | Microsoft 365 / Exchange Online |
| Priority | High |
| Reported By | Multiple users |
| Affected Users | 12 users |
| Affected Service | Exchange Online |
| Status | Escalated |
| Support Level | Level 1 → Level 2 |

## 2. Issue Description

Multiple users reported that they could receive emails but could not send outgoing messages.

**User Statement:**

"Several members of our department cannot send emails. Messages remain in the Outbox or users receive delivery failure notifications. We need email working because this is affecting our daily operations."

## 3. Initial Assessment

The first objective was to determine whether the issue was isolated to individual Outlook clients or affected the wider organisation.

**Questions asked:**

1. When did the issue first occur?
2. How many users are affected?
3. Are all affected users in the same department?
4. Can users receive incoming emails?
5. Does the issue occur in Outlook on the Web?
6. Are users receiving Non-Delivery Reports (NDRs)?
7. What are the error messages and approximate failure times?

**Information collected:**

- The issue started approximately 20 minutes ago.
- Twelve users reported the same problem.
- Users could receive incoming emails.
- Several users reported failed outgoing messages.
- The issue occurred in both Outlook Desktop and Outlook on the Web.
- Users provided screenshots of the error messages and examples of affected messages.

**Initial Assessment:**

Because multiple users were affected across different Outlook clients, the issue was unlikely to be caused by a single local Outlook installation.

A possible Exchange Online mail flow or organisation-level issue required further investigation.

## 4. Level 1 Troubleshooting Steps

### Step 1 — Determine the Scope

**Action:**

Contacted affected users and collected the number of users, affected services and approximate start time.

**Result:**

Twelve users were affected.

**Finding:**

The issue was not isolated to one user or one computer.

### Step 2 — Compare Outlook Desktop and Outlook on the Web

**Action:**

Asked affected users to test sending emails through Outlook on the Web.

**Result:**

The same sending issue occurred in Outlook on the Web.

**Finding:**

The issue was unlikely to be limited to the Outlook Desktop client, local OST cache or Outlook Profile.

### Step 3 — Check Microsoft 365 Service Health

**Action:**

Checked Microsoft 365 Admin Center → Health → Service health.

**Result:**

No relevant active Exchange Online service incident was identified during the initial check.

**Finding:**

There was no confirmed Microsoft-reported service incident explaining the issue.

This did not rule out a tenant-specific or configuration-related problem.

### Step 4 — Collect Message Failure Evidence

**Action:**

Collected the following information from affected users:

- Sender email addresses
- Recipient email addresses
- Approximate sending time
- Email subject
- Screenshots of error messages
- Available Non-Delivery Reports (NDRs)

**Result:**

Several users reported similar outgoing email failures.

**Finding:**

The repeated failure pattern suggested that a shared mail flow or Exchange Online configuration issue might be involved.

### Step 5 — Review Level 1 Scope and Permissions

**Action:**

Reviewed the troubleshooting evidence and determined whether further investigation required Exchange Admin Center access or higher-level administrative permissions.

**Result:**

Further investigation required access to Exchange Online mail flow configuration and administrative diagnostic tools.

The Level 1 technician did not have authorisation to modify organisation-wide mail flow settings.

## 5. Level 1 Findings

| Investigation | Result |
|---|---|
| Number of affected users | 12 |
| Outlook Desktop | Sending failed |
| Outlook on the Web | Sending failed |
| Incoming emails | Working |
| Service Health | No relevant active incident identified |
| Error evidence | Similar outgoing email failures |
| Confirmed root cause | Not yet confirmed |

**Important:**

The root cause was not confirmed at Level 1.

A possible Exchange Online mail flow or tenant-level configuration issue was identified, but further investigation was required.

## 6. Escalation to Level 2

**Escalation Required:** Yes

**Escalated To:** Level 2 Support / Exchange Online Administrator

**Reason for Escalation:**

- Multiple users were affected.
- The issue occurred across Outlook Desktop and Outlook on the Web.
- The problem was not isolated to one local client.
- Further investigation required Exchange Online administrative access.
- Level 1 did not have authorisation to inspect or modify the relevant organisation-level configuration.

## 7. Escalation Notes

**Escalation Summary:**

"Multiple users (12) are unable to send outgoing emails through Exchange Online. Incoming email delivery appears to be working. The issue occurs in both Outlook Desktop and Outlook on the Web, suggesting that the problem is not limited to a local Outlook client.

Microsoft 365 Service Health was checked, and no relevant active Exchange Online incident was identified during the initial investigation.

Similar outgoing email failures were reported by multiple users. Sender and recipient details, approximate timestamps, message subjects and available NDR evidence have been collected.

Further investigation is required by Level 2 Support or an Exchange Online Administrator. Please review Message Trace, mail flow configuration, transport rules and relevant Exchange Online diagnostics to identify the root cause."

## 8. Recommended Level 2 Investigation

The following are recommended next steps for the authorised Level 2 technician.

1. Run Exchange Online Message Trace for affected messages.
2. Review message events such as Receive, Fail, Defer and Deliver.
3. Inspect relevant transport rules and mail flow configuration.
4. Check whether a connector or outbound mail flow configuration is involved.
5. Review any relevant administrative changes made shortly before the incident.
6. Identify the confirmed root cause.
7. Apply an authorised corrective action.
8. Retest email delivery with affected users.

**Note:** These are proposed investigation steps. They have not been performed or confirmed in this simulated Level 1 case.

## 9. Verification Requirements

The ticket should remain open or in progress until the issue is investigated and service recovery is confirmed.

| Verification Item | Required Result |
|---|---|
| Message Trace | Successful processing and delivery |
| Outgoing email | Successfully sent |
| Incoming email | Working |
| Outlook Desktop | Sending successfully |
| Outlook on the Web | Sending successfully |
| Affected users | Confirmed recovery |
| Root cause | Documented by responsible support team |

## 10. Final Ticket Status

**Status:** Escalated — In Progress

**Level 1 Responsibility Completed:**

- Identified the scope and impact.
- Compared Desktop and Web behaviour.
- Checked Microsoft 365 Service Health.
- Collected relevant error information.
- Documented findings and uncertainty.
- Escalated to the appropriate support team.

**Final Outcome:**

The issue was successfully escalated to Level 2 Support. The root cause and final resolution remain pending further investigation.

---

# Comparison — Case 01 vs Case 02

| Area | Case 01 | Case 02 |
|---|---|---|
| Affected Users | 1 | 12 |
| Problem Scope | Local client | Multiple users / service |
| Initial Investigation | Outlook settings | Scope, Web test, Service Health |
| Root Cause | Confirmed | Not confirmed |
| Level 1 Action | Corrected Work Offline setting | Collected evidence |
| Escalation | Not required | Required |
| Final Status | Resolved | Escalated — In Progress |

Key Lessons

Case 01 — Independent Troubleshooting

A Level 1 technician should be able to resolve common Outlook client issues by following a structured troubleshooting process.

Case 02 — Correct Escalation

A Level 1 technician is not expected to resolve every Microsoft 365 issue.

The technician must recognise when an issue exceeds their access or authorisation, collect useful evidence, document the investigation and escalate it to the correct support team.

Professional IT Support is not just about fixing problems. It is also about knowing what to investigate, what to document and when to escalate.
