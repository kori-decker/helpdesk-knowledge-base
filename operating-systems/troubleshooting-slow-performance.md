# Troubleshooting Slow Performance in Windows

## Article Information

| Field | Details |
|---|---|
| Article ID | KB-002 |
| Category | Operating Systems |
| Applicable Systems | Windows 10, Windows 11 |
| Last Updated | 2026-12-18 |

## Overview

This article outlines the steps for diagnosing and resolving slow system performance on Windows workstations.

## Symptoms

- Windows takes an unusually long time to start up.
- Applications take longer than expected to open or load.
- The loading cursor remains visible for extended periods.
- System freezes or becomes unresponsive when switching between applications.
- Delayed response to keyboard or mouse input.
- Web pages load slowly.

## Possible Causes

- Excessive CPU, memory, or disk utilization.
- Insufficient available storage space.
- Excessive applications configured to run at startup.
- Excessive background processes.
- Outdated operating system or device drivers.
- Malware or unwanted software.
- System overheating resulting in thermal throttling.
- Insufficient hardware specifications for the workload.
- Failing or malfunctioning storage drive.
- Corrupted operating system files.

## Troubleshooting

### Step 1 - Identify the Problem

**Gather information from the end user:**

- When did you first notice a decrease in system performance?
- Is the computer always slow, or does it only occur during specific tasks?
- Is the entire system affected, or only specific applications?
- Have any hardware, software, or system settings been changed recently?
- Have you received any error messages or experienced applications becoming unresponsive?
- When was the last time you restarted the computer?
- Have you already tried anything to resolve the issue?

**Perform initial checks:**

- Attempt to reproduce the reported performance issue.
- Open affected applications and observe their response times.
- Compare performance during internet-dependent and offline tasks to determine whether the issue is network-related.
- Visually inspect the workstation for physical damage, excessive dust accumulation, or obstructed ventilation.
- Check for potential signs of overheating, such as excessive heat or unusually loud fan operation.

### Step 2 - Determine the Cause

- Open Task Manager and check CPU, memory, and disk utilization for excessive resource consumption.
- Review startup applications to identify unnecessary programs running at startup. 
- Check available storage space in Windows Storage settings.
- Monitor disk utilization, transfer speeds, and response times in Task Manager.
- Check drive health using SMART diagnostics if necessary.
- Compare the workstation's hardware specifications against the requirements of affected applications.
- Check for corrupted system files using `sfc /verifyonly` from an elevated Command Prompt, if authorized.
- Run an antivirus scan to identify potential malware infections.
- Check for pending Windows updates and outdated device drivers.
- Use an approved hardware monitoring utility, such as HWiNFO, to check component temperatures and identify thermal throttling.
- If slow performance is isolated to network-dependent activities, investigate potential network connectivity or performance issues.

### Step 3 - Resolve the Issue

**For excessive resource utilization:**
- Close unnecessary applications and background processes.
- Restart unresponsive applications contributing to excessive resource consumption.
- Avoid terminating essential system processes or services.

**For excessive startup applications:**
- Disable unnecessary startup applications through Task Manager.

**For insufficient storage space:**
- Use Windows Storage settings or Disk Cleanup to remove unnecessary temporary files.
- Remove unused applications and unnecessary user files with appropriate authorization.

**For failing HDD or SSD:**
- Minimize unnecessary use of the affected drive to reduce the risk of further data loss.
- Follow organizational data backup and recovery procedures.
- Refer to the Escalation Criteria section for hardware replacement.

**For insufficient hardware specifications:**
- Reduce unnecessary resource consumption.

**For corrupted operating system files:**
- Repair corrupted system files using `sfc /scannow` from an elevated Command Prompt, if authorized.

**For malware infection:**
- Use approved antivirus software to quarantine or remove detected threats.
- Follow organizational security and escalation procedures.

**For outdated operating system or drivers:**
- Install approved Windows updates.
- Update outdated device drivers using trusted sources.
- Restart the computer if required.

**For system overheating:**
- Remove dust buildup using appropriate cleaning procedures.
- Remove obstructions blocking ventilation.
- Ensure adequate airflow around the computer.

### Step 4 - Verify Functionality

- Restart the computer, if appropriate, and verify that startup performance has improved.
- Test file creation, saving, and transfer speeds.
- Test application launch times, responsiveness, and web browsing performance.
- Recheck system resource utilization and component temperatures, as applicable.
- Attempt to reproduce the original issue to confirm it no longer occurs.
- Confirm with the end user that system performance has improved and the original issue has been resolved.

### Step 5 - Document the Resolution

**Document the following information in the support ticket:**
- Reported issue and symptoms.
- Diagnostic tests performed and their results.
- Identified cause of the issue, if confirmed.
- Troubleshooting steps taken.
- Results of functionality verification.
- End-user confirmation that the issue has been resolved.

## Escalation Criteria

Escalate the issue if:

- Insufficient storage space cannot be resolved through standard storage cleanup procedures.
- Hardware failure is suspected or confirmed.
- The workstation requires a hardware upgrade to meet workload requirements.
- System file corruption is suspected or confirmed and cannot be repaired.
- A malware infection requires escalation according to organizational security policies.
- Performance issues persist after standard troubleshooting procedures have been completed.
- Overheating persists after addressing dust buildup and airflow obstructions.
- Resolving the issue requires permissions, authorization, or resources beyond the technician's authority.

When escalating, document:

- Reported symptoms
- Affected user and system
- Troubleshooting steps performed
- Relevant error messages
- Results of troubleshooting
