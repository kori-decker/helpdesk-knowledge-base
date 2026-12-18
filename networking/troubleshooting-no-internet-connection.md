# Troubleshooting No Internet Connection in Windows

## Article Information

| Field | Details |
|---|---|
| Article ID | KB-001 |
| Category | Networking |
| Applicable Systems | Windows 10, Windows 11 |
| Last Updated | 2026-12-18 |

## Overview

This article outlines the steps for diagnosing and resolving internet connectivity issues on Windows workstations.

## Symptoms

- Error messages indicating no internet connection.
- Unable to load websites or access internet-dependent applications.
- Network icon in the Windows taskbar indicates no internet access.

## Possible Causes

- Incorrect network configuration (IP address, subnet mask, default gateway, or DNS).
- DHCP communication failure resulting in an APIPA address (169.254.x.x).
- Loose, disconnected, or faulty ethernet cable.
- Disabled, improperly installed, or faulty network interface card (NIC).
- Disconnected Wi-Fi or poor wireless signal.
- Improperly configured or malfunctioning router.
- Unavailable or malfunctioning DNS server.
- Internet service provider (ISP) outage.

## Troubleshooting

### Step 1 - Identify the problem

**Gather information from the end user:**
- When did you first notice the issue?
- Have you recently changed any settings or installed any software or updates?
- Are you unable to access all websites and applications, or only specific ones?
- Do you normally connect through an Ethernet cable or Wi-Fi?
- Are other devices or coworkers experiencing the same issue?
- Have you received any error messages?
- Have you already tried anything to resolve the issue?

**Perform initial checks:**
- Attempt to reproduce the reported connectivity issue.
- For wired connections, verify that the Ethernet cable is securely connected at both ends.
- Test with a known-good cable if a faulty cable is suspected.
- For wireless connections, verify that Wi-Fi is enabled and airplane mode is disabled.
- Check available wireless networks through the network icon in the Windows taskbar.
- Verify that the workstation is connected to the intended wireless network or attempt to reconnect if disconnected.

### Step 2 - Determine the Cause

**Run `ipconfig /all` to check the workstation's network configuration.**
- Verify the IP address, subnet mask, default gateway, and DNS servers.
- Check for an APIPA address (169.254.x.x), which may indicate a DHCP communication failure.
- Verify that the network configuration is correct.

**Perform connectivity tests to isolate the issue:**
- ping `127.0.0.1` to verify local TCP/IP functionality.
- ping the workstation's own IP address to verify that the local TCP/IP stack responds to the workstation's assigned IP address.
- ping a device on the local network to test local network connectivity.
- ping the default gateway to test connectivity to the router.
- ping `8.8.8.8` to test external IP connectivity.
- `nslookup google.com` to test DNS resolution.

**Narrow down the results:**
- An APIPA address may indicate DHCP failure.
- Failure to reach the default gateway may indicate a local network or gateway issue.
- Successful gateway communication but failed external connectivity may indicate a routing, firewall, or ISP issue.
- Successful external IP connectivity but failed DNS resolution may indicate a DNS issue.

**Note:** A failed ping does not necessarily indicate a loss of connectivity as ICMP traffic may be blocked by network devices or firewall. Use additional troubleshooting methods when necessary.


### Step 3 - Resolve the Issue

**For incorrect network configuration:**
- Verify whether the workstation uses DHCP or static IP addressing.
- For DHCP, verify that automatic IP addressing is enabled and run `ipconfig /release` followed by `ipconfig /renew` to release the current DHCP lease and request a new one.
- For static addressing, correct the network configuration using approved static IP settings.

**Note:** `ipconfig /release` temporarily disrupts network connectivity and must be considered if connected to the workstation remotely.

**For DHCP communication failure:**
- Verify that DHCP is enabled on the network adapter.
- Verify that the workstation is connected to the intended network.
- Attempt to renew the IP address using `ipconfig /renew`.

**For network adapter issues:**
- Verify that the network adapter is enabled in Windows.
- Check Device Manager for hardware or driver errors.
- Update or reinstall the network adapter driver if necessary.
- Verify that the network adapter is enabled in BIOS/UEFI if it is not detected.
- Replace faulty hardware with authorization.

**For wireless connectivity issues:**
- Disconnect and reconnect to the intended wireless network.
- Move the workstation closer to the wireless access point if signal strength is poor.

**For DNS resolution failure:**
- Verify that the configured DNS servers are correct.
- Clear the local DNS cache if incorrect cached records are suspected using `ipconfig /flushdns`.
- Correct the DNS configuration using approved DNS server addresses.

**For router or ISP issues:**
- Determine whether multiple devices are affected.
- Check for known network or ISP outages.


### Step 4 - Verify Functionality

- Run `ipconfig /all` to verify that the workstation has a valid network configuration.
- Access a known working website to verify internet access.
- Test previously affected internet-dependent applications to ensure they function as expected.
- Confirm with the end user that the original issue has been resolved.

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

- The issue persists after standard troubleshooting procedures have been exhausted.
- Multiple users or workstations are affected.
- DHCP or DNS failures persist after workstation-level troubleshooting.
- The issue requires configuration changes or replacement of network infrastructure, such as routers, switches, or wireless access points.
- A network infrastructure failure or ISP outage is suspected.
- Resolving the issue requires permissions or authorization beyond the technician's support role.

When escalating, document:

- Reported symptoms
- Affected users and systems
- Troubleshooting steps performed
- Relevant error messages
- Results of troubleshooting
