# Microsoft 365 Runbook

## 1. Purpose

This runbook provides a practical troubleshooting process for common Microsoft 365 user issues.

It is designed for IT Service Desk and Technical Support scenarios.

## 2. General Troubleshooting Workflow

Follow these steps when investigating a Microsoft 365 issue:

1. **Identify the issue**

   - What is the user trying to do?
   - What error message appears?
   - When did the issue start?
   - Is the issue affecting one user or multiple users?

2. **Check Microsoft 365 Service Health**

   - Open Microsoft 365 Admin Center.
   - Go to **Health → Service health**.
   - Check for relevant service incidents or advisories.

3. **Check the User Account**

   - Confirm the user account exists and is enabled.
   - Check whether the user can sign in.
   - Check whether the issue is limited to one user.

4. **Check Licence and Service Availability**

   - Confirm the required Microsoft 365 licence is assigned.
   - Check whether the required service plan is enabled.
   - Check for licence assignment errors.

5. **Check the Application**

   - Test the service using a web browser.
   - Compare the result with the desktop application.
   - Check for application errors, connectivity issues or outdated software.

6. **Resolve or Escalate**

   - Apply only authorised troubleshooting actions.
   - Verify the result with the user.
   - Escalate unresolved issues with supporting evidence.

## 3. Common Microsoft 365 Issues

### 3.1 User Cannot Sign In

**Symptoms**

- User cannot access Microsoft 365.
- Sign-in error appears.
- User is repeatedly prompted to sign in.

**Troubleshooting**

1. Confirm the username and sign-in URL.
2. Check whether other users are affected.
3. Check Microsoft 365 Service Health.
4. Review the user's account status.
5. Check the sign-in error and relevant Entra ID sign-in logs, if authorised.
6. Determine whether the issue relates to authentication, MFA, Conditional Access or account configuration.

**Resolution / Escalation**

- Follow the organisation's identity verification and account recovery procedure.
- Escalate suspected Conditional Access or authentication policy issues to the appropriate administrator.

### 3.2 Outlook Cannot Send or Receive Emails

**Symptoms**

- Emails remain in the Outbox.
- User cannot send or receive emails.
- Outlook displays a connection error.

**Troubleshooting**

1. Confirm whether the user can access Outlook on the web.
2. Check the Outlook connection status.
3. Check whether the mailbox is accessible.
4. Check Microsoft 365 Service Health for Exchange Online incidents.
5. Check the Outbox and Send/Receive status.
6. Determine whether the issue affects sending, receiving or both.
7. If authorised, investigate message trace in Exchange Admin Center.

**Resolution / Escalation**

- If Outlook on the web works but desktop Outlook does not, investigate the local Outlook client.
- If both fail, investigate mailbox, Exchange Online or service-side issues.
- Escalate with error messages and message trace results where available.

### 3.3 Microsoft Teams Cannot Connect

**Symptoms**

- Teams cannot sign in.
- Calls or meetings fail.
- Messages cannot be sent.

**Troubleshooting**

1. Confirm whether the user can sign in to Microsoft 365.
2. Check Microsoft 365 Service Health for Teams incidents.
3. Test Teams on the web.
4. Check whether the issue affects chat, calls, meetings or all features.
5. Check the user's licence and Teams service availability.
6. Record any error messages.

**Resolution / Escalation**

- If Teams on the web works, investigate the desktop application.
- If multiple users are affected, investigate a possible service incident.
- Escalate suspected account or service configuration issues.

### 3.4 OneDrive Cannot Sync Files

**Symptoms**

- Files are not syncing.
- Sync errors appear.
- User cannot access shared files.

**Troubleshooting**

1. Confirm whether the user can access OneDrive on the web.
2. Check Microsoft 365 Service Health.
3. Check the OneDrive sync client status.
4. Identify whether the issue affects one file, one folder or all files.
5. Check available local disk space.
6. Check file names, file paths and synchronisation error messages.
7. For shared files, confirm the user's access permissions.

**Resolution / Escalation**

- If web access works but local sync fails, investigate the sync client.
- If access is denied, investigate permissions through the appropriate owner or administrator.
- Escalate persistent sync or permission issues.

### 3.5 SharePoint Access Denied

**Symptoms**

- User receives an access denied message.
- User cannot open a SharePoint site or document.
- Shared content is unavailable.

**Troubleshooting**

1. Confirm the SharePoint site or document URL.
2. Check whether the user can access other SharePoint content.
3. Determine whether the issue affects one user or multiple users.
4. Check Microsoft 365 Service Health.
5. Confirm the user's expected access with the site or document owner.
6. Ask the authorised site owner or administrator to review permissions.

**Resolution / Escalation**

- Do not grant permissions without approval.
- Escalate unresolved access issues to the SharePoint administrator or site owner.

## 4. Escalation Criteria

Escalate the incident when:

- Multiple users are affected.
- Microsoft 365 Service Health reports a relevant incident.
- The issue requires administrator permissions.
- Authentication or Conditional Access policies may be involved.
- Mail flow or Exchange Online configuration requires investigation.
- The issue remains unresolved after standard troubleshooting.

Include the following information:

- Affected user(s)
- Affected service
- Issue description
- Time the issue started
- Error messages or screenshots
- Troubleshooting steps completed
- Test results
- Business impact

## 5. Troubleshooting Principles

- Identify the scope before making changes.
- Check Service Health before assuming a local problem.
- Compare web and desktop application behaviour.
- Collect evidence before escalating.
- Follow least-privilege and authorisation requirements.
- Do not make unapproved account, licence or permission changes.
- Verify the outcome before closing the ticket.
