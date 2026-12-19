# Troubleshooting Active Directory Account Lockouts

## Article Information

| Field | Details |
|---|---|
| Article ID | KB-004 |
| Category | Account & Access Management |
| Applicable Systems | Windows, Active Directory Domain Services (AD DS) |
| Last Updated | 2026-12-19 |

## Overview

An Active Directory account lockout occurs when the number of failed authentication attempts reaches the threshold defined in the lockout policy, causing the account to become locked. This security feature helps protect user accounts from unauthorized access.

A locked account may prevent an end user from logging into their workstation or accessing domain resources. This article outlines the steps to identify the cause of an account lockout, restore account access, and prevent recurring lockouts.

## Symptoms

- Unable to log into a domain-connected workstation.
- Error messages indicating that the user's account is locked out.
- Unable to access shared files, folders, or other domain resources.
- Account becomes locked again after being unlocked.

**Common Windows error message:** "The referenced account is currently locked out and may not be logged on to."

## Possible Causes

- Repeated attempts to log in using an incorrect password.
- User attempting to log in with an old password after changing it.
- Outdated credentials stored in Windows Credential Manager.
- Applications or other devices attempting to authenticate using an old password.
- Mapped network drives using outdated credentials.
- Scheduled tasks or services configured with outdated credentials.
- Unauthorized login attempts, such as a brute-force attack.

## Troubleshooting

### Step 1 - Identify the Problem

**Gather information from the end user:**

- When did you first encounter this issue?
- What error message are you receiving?
- Has your account been locked out recently, or is this the first time?
- When was the last time you changed your password?
- Do you suspect anyone else may have access to your credentials?
- What devices or applications do you frequently use?
- Are you unable to log into your workstation, access specific files and applications, or both?

**Perform initial checks:**
- Verify the end user's identity according to the organization's identity verification procedures before continuing.
- Locate the user's account in Active Directory Users and Computers (ADUC).
- Open the user's account properties and navigate to the Account tab to check whether the account is locked out.
- Check whether the account is disabled or the password has expired instead.
- Determine whether the issue is isolated to one user or affects multiple users.
- Review existing help desk tickets for previous account lockouts or related authentication issues.

### Step 2 - Determine the Cause

- Review the user's recent login attempts and password changes.
- Review the Security logs in Event Viewer on the relevant domain controllers.
- Check for Event ID 4740 to identify when the account was locked out and the potential source of the lockout.
- Review Event IDs 4625, 4771, and 4776 for additional information regarding failed authentication attempts.
- Check the affected device for outdated credentials stored in Windows Credential Manager, mapped network drives, applications, scheduled tasks, or services.
- Determine whether the failed authentication attempts originated from a device or application recognized by the user.
- Escalate suspected unauthorized login attempts to the appropriate security team.

**Note:** Access to domain controller security logs may require additional permissions. Escalate the issue if the necessary permissions are unavailable.

### Step 3 - Resolve the Issue

**For incorrect password attempts:**
- Locate the user's account in Active Directory Users and Computers (ADUC).
- Open the account properties and navigate to the Account tab.
- Select the option to unlock the account and apply the changes.
- If the user has forgotten their password, reset it according to the organization's password reset procedures.
- If a temporary password is issued, select "User must change password at next logon."
- Have the user attempt to log in again.

**Note:** A password reset is not necessary if the user knows their correct password and unauthorized login attempts are not suspected.

**For outdated stored credentials:**
- Open Credential Manager through the Control Panel.
- Select Windows Credentials and locate any outdated credentials associated with the affected account.
- Update or remove the outdated credentials.
- Disconnect any affected mapped network drives.
- Unlock the user's account.
- Reconnect the network drives using the correct credentials.
- Verify that the user's account does not become locked again.

**Note:** Only remove or update credentials associated with the affected account to avoid disrupting access to unrelated resources.

**For outdated credentials used by applications, scheduled tasks, or services:**
- Identify the application, scheduled task, or service using outdated credentials.
- Determine its purpose and whether updating its credentials could affect other users or business operations.
- Refer to Escalation Criteria for issues involving unfamiliar applications, tasks, or services, or those requiring additional permissions.
- Update the outdated credentials if authorized to do so.
- Unlock the user's account once the cause of the lockout has been resolved.
- Verify that the affected application, scheduled task, or service continues to function properly.

**Note:** Do not modify service or scheduled task credentials without proper authorization and an understanding of their purpose.

**For suspected unauthorized login attempts:**
- Document the suspicious authentication attempts, including timestamps and the source of the attempts, if available.
- Notify the appropriate security team according to the organization's incident response procedures.
- Do not manually unlock the account until authorized to restore access.
- Reset the user's password if instructed to do so.
- Unlock the account once approved by the appropriate team.
- Monitor for recurring account lockouts or suspicious authentication attempts.

**Note:** Suspected unauthorized login attempts should be treated as a potential security incident and handled according to the organization's security policies.

### Step 4 - Verify Functionality

- Verify that the end user can successfully log into their account.
- Verify that the end user can access required domain resources, including shared files and folders.
- Confirm that any affected applications, mapped network drives, scheduled tasks, or services are functioning properly.
- Check for continued failed authentication attempts, if applicable.
- Verify that the user's account does not become locked again.
- Confirm with the end user that the issue has been resolved.

### Step 5 - Document the Resolution

**Document the following information in the support ticket:**
- Reported issue and symptoms.
- Diagnostic tests performed and their results.
- Identified cause of the issue, if confirmed.
- Troubleshooting steps taken.
- Results of functionality verification.
- End-user confirmation that the issue has been resolved.
- Source of the failed login attempts, if identified.
- Any security concerns or escalations.

**Note:** Never include user passwords or other sensitive credentials in support tickets.

## Escalation Criteria

Escalate the issue if:

- The account continues to become locked after standard troubleshooting procedures have been exhausted.
- The source of the failed authentication attempts cannot be identified.
- Unauthorized authentication attempts are suspected.
- Multiple users are experiencing unexpected account lockouts.
- Resolving the issue requires updating credentials for applications, scheduled tasks, or services outside the technician's authorization.
- Resolving the issue could disrupt business operations.
- Additional administrative permissions are required to investigate or resolve the issue.

When escalating, document:

- Reported symptoms
- Affected user and system
- Troubleshooting steps performed
- Relevant error messages
- Results of troubleshooting
