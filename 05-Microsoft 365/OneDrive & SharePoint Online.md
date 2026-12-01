# 05 — OneDrive & SharePoint Online

## 1. Overview

This document covers the fundamentals of Microsoft OneDrive for Business and SharePoint Online, including file storage, sharing, permissions, synchronisation, and common troubleshooting scenarios.

The purpose is to understand how these services work and how to investigate common file access and synchronisation issues in an IT Support environment.

## 2. Core Concepts

### 2.1 OneDrive for Business

OneDrive for Business is a cloud-based file storage service designed for individual users.

Common uses:
- Storing personal work files.
- Accessing files across multiple devices.
- Sharing files with other users.
- Synchronising cloud files with a local computer.

### 2.2 SharePoint Online

SharePoint Online is a cloud-based collaboration and document management platform.

Common uses:
- Storing department and team documents.
- Managing shared document libraries.
- Controlling access to files and folders.
- Supporting team collaboration.

### 2.3 OneDrive vs SharePoint

| Feature | OneDrive for Business | SharePoint Online |
|---|---|---|
| Primary purpose | Individual work files | Team and organisational content |
| Ownership context | Individual user | Site or organisation |
| Collaboration | File sharing | Shared libraries and collaboration |
| Permissions | Individual sharing permissions | Site, library, folder and file permissions |
| Synchronisation | OneDrive sync client | OneDrive sync client can sync libraries |

**Important:** OneDrive and SharePoint are integrated services. A user's OneDrive is based on SharePoint technology, but they serve different collaboration purposes.

## 3. SharePoint Structure

A typical SharePoint information structure:

```text
SharePoint Site
    |
    └── Document Library
            |
            ├── Folder A
            │     ├── File 1
            │     └── File 2
            |
            └── Folder B
                  └── File 3
```

### Key Components

| Component | Description |
|---|---|
| SharePoint Site | A collaboration space for a team or department |
| Document Library | A location for storing and organising documents |
| Folder | Used to organise files within a library |
| File | An individual document or resource |

## 4. Permissions and Access Control

SharePoint permissions can be assigned at different levels.

### 4.1 Permission Levels

| Permission | Description |
|---|---|
| Owner | Can manage the site and its settings |
| Member | Usually has permission to edit site content |
| Visitor | Usually has read-only access |
| Can View | Allows users to view shared content |
| Can Edit | Allows users to modify shared content |

Actual permissions depend on the site's configuration and assigned permission levels.

### 4.2 Permission Inheritance

SharePoint permissions can be inherited from a parent object.

For example:

```text
SharePoint Site
    |
    └── Document Library
            |
            └── Folder
                  |
                  └── File
```

A file may inherit permissions from its parent library or folder.

However, unique permissions can also be configured at a lower level.

**Important:** Access to a SharePoint site does not automatically guarantee access to every file within that site.

## 5. OneDrive Synchronisation

The OneDrive sync client allows users to access cloud files through File Explorer.

### 5.1 Files On-Demand

| Status | Meaning |
|---|---|
| Online-only | File is stored in the cloud and downloaded when opened |
| Locally available | File has been downloaded and is available locally |
| Always keep on this device | File is kept locally while continuing to synchronise with the cloud |

**Important:** Always keep on this device does not mean the file stops synchronising with OneDrive.

### 5.2 Common Synchronisation Problems

Possible causes include:

- OneDrive is not running.
- The user needs to sign in again.
- Synchronisation is paused.
- Network connectivity problems.
- Insufficient cloud storage.
- File or folder permission issues.
- File name or path restrictions.
- Synchronisation conflicts.

## 6. Troubleshooting SOP

### Case 1 — SharePoint Access Denied

**Issue:**

The user can access a SharePoint site but cannot open a specific document.

**Possible Causes:**

- The user does not have permission to access the file.
- The file has unique permissions.
- The user is signed in with the wrong account.
- The sharing link has expired or has an incorrect access scope.
- The file has been moved or deleted.

**Troubleshooting Steps:**

1. Confirm the affected SharePoint site and file.
2. Ask whether the user can access other documents in the same library.
3. Confirm that the user is signed in with the correct account.
4. Check the user's site membership and library permissions.
5. Check the permissions of the specific file or folder.
6. Review the sharing link and its access scope.
7. Contact the file owner or SharePoint administrator if additional permissions are required.
8. Check Microsoft 365 Service Health if multiple users are affected.

**Resolution:**

Grant the appropriate access only after authorisation from the relevant file or site owner.

**Verification:**

- Ask the user to reopen the document.
- Confirm that the user has the intended level of access.
- Confirm that other unrelated permissions have not been changed.

**Escalation:**

Escalate to the SharePoint administrator if the issue involves complex permissions, broken inheritance, or organisation-wide access problems.

### Case 2 — OneDrive Not Syncing

**Issue:**

The user reports that files are not synchronising between their local computer and OneDrive.

**Possible Causes:**

- OneDrive is not running.
- The user is signed out.
- Synchronisation is paused.
- Network connectivity issues.
- Storage quota exceeded.
- File name or path restrictions.
- Permission problems.
- Synchronisation conflicts.

**Troubleshooting Steps:**

1. Check whether the OneDrive application is running.
2. Check the OneDrive system tray icon and synchronisation status.
3. Confirm that the user is signed in.
4. Check whether synchronisation is paused.
5. Review any displayed synchronisation error.
6. Check available cloud storage.
7. Compare the affected local files with the files available through OneDrive on the Web.
8. Check the affected file's name, path and permissions.
9. Confirm whether important local changes have successfully synchronised before considering a reset or reconfiguration.

**Resolution:**

Apply the appropriate fix based on the confirmed cause.

Examples:
- Sign in again if authentication has expired.
- Resume synchronisation if it was paused.
- Resolve storage or file restrictions.
- Correct permissions where authorised.

**Verification:**

- Confirm that the OneDrive status indicates synchronisation is complete.
- Check that the affected files appear in OneDrive on the Web.
- Confirm that the latest file changes are available.

**Escalation:**

Escalate if synchronisation continues to fail after standard checks or if there is a risk of data loss.

## 7. Practical Troubleshooting Decision Tree

```text
User reports a file access or sync issue
                |
                v
       Identify the service
                |
        +-------+--------+
        |                |
        v                v
   SharePoint         OneDrive
        |                |
        v                v
 Check site/file     Check sync client
 permissions         and sign-in status
        |                |
        v                v
 Check account       Check sync errors
 and sharing link    and storage
        |                |
        +-------+--------+
                |
                v
       Identify root cause
                |
                v
       Apply authorised fix
                |
                v
       Verify with the user
                |
                v
      Document or escalate
```

## 8. Safety and Data Protection

Before changing permissions, resetting OneDrive, or unlinking a device:

- Confirm the user's identity and authorisation.
- Check whether important local files have synchronised.
- Protect files that exist only on the local device.
- Confirm the expected impact of the proposed change.
- Follow organisational data protection and change management procedures.

Do not immediately delete local synchronisation folders or reset the sync client without understanding the potential data impact.

## 9. Learning Resources

- Microsoft OneDrive documentation: https://learn.microsoft.com/en-us/sharepoint/onedrive
- SharePoint Online documentation: https://learn.microsoft.com/en-us/sharepoint/
- SharePoint permissions: https://learn.microsoft.com/en-us/sharepoint/understanding-permission-levels
- OneDrive sync troubleshooting: https://learn.microsoft.com/en-us/sharepoint/troubleshoot/sync/

---
