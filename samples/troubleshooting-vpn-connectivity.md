# Troubleshooting Guide: VPN Connectivity Issues
**Document Type:** Troubleshooting Guide
**Category:** Network / Remote Access
**Audience:** Level 1 Help Desk Technicians
**Last Updated:** 2026-05-29
**Author:** Carlton J. Burney
**Review Cycle:** Quarterly
**Estimated Resolution Time:** 5–30 minutes

---

## Purpose

This guide walks through the most common VPN connectivity issues in order of frequency. Work through each section in sequence. Each step tells you exactly what to check and what the result should look like.

---

## Before You Start Troubleshooting

Collect this information from the user before beginning:

- [ ] Operating system and version (Windows 10/11, macOS, iOS, Android)
- [ ] VPN client and version (GlobalProtect, Cisco AnyConnect, FortiClient, etc.)
- [ ] Error message (exact text, screenshot if possible)
- [ ] When it last worked
- [ ] What changed recently (Windows update, new device, password change, new location)
- [ ] Current location (home, hotel, coffee shop, another office)

---

## Issue 1 — VPN Client Won't Connect: "Authentication Failed"

**Symptoms:** User enters credentials, gets "Authentication Failed," "Invalid credentials," or "Login failed."

### Check 1.1 — Verify the credentials are correct
1. Ask the user to confirm their username format — some VPNs require:
   - `username` only
   - `DOMAIN\username`
   - `username@domain.com`
2. Ask the user to try their password on a different system (webmail, Teams) to confirm it's not expired
3. If the password is expired, direct the user to the password reset portal

**Expected result after fix:** User logs in successfully.

### Check 1.2 — Verify MFA / token
If MFA is required:
1. Confirm the user has the authenticator app installed and working
2. Ask if they received the MFA prompt
3. If no prompt: check if the user's MFA registration is still active in Entra ID

**Expected result:** MFA prompt appears and user approves it.

### Check 1.3 — Account lockout
1. In Active Directory or Entra ID, search for the user account
2. Check **Account is locked out** status
3. If locked: unlock the account, note the lockout source, and advise the user

---

## Issue 2 — VPN Client Connects But No Network Access

**Symptoms:** VPN shows "Connected" but user cannot reach internal resources, shared drives, or intranet sites.

### Check 2.1 — Confirm VPN is actually tunneling traffic
1. Ask the user to open Command Prompt and run:
   ```
   ipconfig /all
   ```
2. Look for the VPN adapter — it should have an internal IP address (typically 10.x.x.x or 172.x.x.x range)
3. Ask the user to ping an internal server by IP address:
   ```
   ping 10.0.0.1
   ```

**Expected result:** Ping returns replies. If it times out, traffic is not routing through the VPN.

### Check 2.2 — Split tunneling vs full tunnel
1. Ask the IT admin if split tunneling is enabled
2. If split tunneling is on, the user's internet traffic goes directly to the internet — only internal traffic routes through VPN
3. Confirm the specific internal resource the user cannot reach and test that specific IP or hostname

### Check 2.3 — DNS resolution
1. Ask the user to run:
   ```
   nslookup internal-server-name
   ```
2. If it resolves: connectivity issue, not DNS
3. If it does not resolve: DNS is not using the internal DNS server over VPN

**Fix:** In VPN client settings, confirm the DNS server is set to the internal DNS server IP, not 8.8.8.8 or 1.1.1.1.

---

## Issue 3 — VPN Disconnects Repeatedly

**Symptoms:** VPN connects but drops every few minutes. User has to reconnect constantly.

### Check 3.1 — Internet connection stability
1. Ask the user to open a speed test or video stream while connected to VPN
2. If the internet itself is unstable, the VPN will drop — this is an ISP issue, not a VPN issue
3. Ask the user to move closer to their router or connect via ethernet

### Check 3.2 — Power management (Windows)
1. Open **Device Manager** → **Network Adapters**
2. Right-click the VPN network adapter → **Properties** → **Power Management**
3. Uncheck **Allow the computer to turn off this device to save power**
4. Click OK and test

**Expected result:** VPN maintains connection without dropping.

### Check 3.3 — Session timeout settings
1. VPN gateways often have idle session timeouts (30 min, 1 hour, 8 hours)
2. If the user is inactive during the drops, this is likely the cause
3. Check the VPN gateway configuration or advise the user to adjust their session timeout setting in the client

---

## Issue 4 — VPN Client Fails to Launch or Install

**Symptoms:** VPN application crashes on startup, will not install, or shows an error before the login screen.

### Check 4.1 — Reinstall the VPN client
1. Uninstall the current client via **Control Panel** → **Programs and Features**
2. Delete any leftover folders in `C:\Program Files\` for the VPN application
3. Download the latest version from the IT portal or vendor
4. Install as administrator (right-click → **Run as administrator**)

**Expected result:** Client installs and opens to the login screen.

### Check 4.2 — Windows compatibility
1. Right-click the VPN installer → **Properties** → **Compatibility**
2. Try running in compatibility mode for Windows 10 if on Windows 11
3. Confirm the VPN client version supports the user's OS version

### Check 4.3 — Conflicting software
1. Some VPN clients conflict with other VPN software, antivirus, or firewall products
2. Check installed programs for other VPN clients (Cisco, GlobalProtect, FortiClient, etc.)
3. Uninstall any that are not in active use

---

## Issue 5 — VPN Won't Connect from a Specific Network (Hotel, Coffee Shop, Client Site)

**Symptoms:** VPN works at home but fails at a specific location. Error is typically "Connection timed out" or "Unable to reach gateway."

### Check 5.1 — Port blocking
Some networks (hotels, airports, public Wi-Fi) block VPN protocols:
- **IPSec VPN** uses UDP port 500 and 4500
- **SSL VPN** uses TCP port 443 — this almost never gets blocked

1. Ask whether the VPN client supports switching to SSL/TLS mode
2. If it does, switch to SSL and test
3. If it does not, the user may need to use a mobile hotspot at that location

### Check 5.2 — Firewall at the remote location
1. Ask the user to turn off the local firewall temporarily and test
2. If it connects with the firewall off, re-enable and add a rule for the VPN application
3. Re-enable the firewall immediately after testing

### Check 5.3 — Mobile hotspot workaround
If the network is blocking VPN and no fix is available:
1. Turn on mobile hotspot on the user's phone
2. Connect the laptop to the hotspot
3. Launch VPN — this bypasses the restrictive network

---

## Escalation Path

**Escalate to Level 2 / Network team if:**
- Authentication is failing for multiple users simultaneously (possible AD/LDAP issue)
- The VPN gateway itself is unreachable by IP (possible infrastructure outage)
- All troubleshooting steps above have been completed without resolution
- The user has a deadline and cannot wait for further L1 troubleshooting

**Information to include in the escalation ticket:**
- Username and device info
- Error message (exact text or screenshot)
- Steps already taken and results
- Network location where the issue occurs
- Whether the issue affects only this user or multiple users

---

## Quick Reference — Common Error Messages

| Error Message | Most Likely Cause | First Check |
|---------------|------------------|-------------|
| Authentication failed | Wrong credentials or expired password | Check 1.1 |
| MFA request timed out | User didn't approve the prompt | Check 1.2 |
| Connection timed out | Port blocked or gateway unreachable | Check 5.1 |
| No network access after connect | DNS or routing issue | Check 2.2 |
| VPN disconnects every 30 min | Session timeout | Check 3.3 |
| Application crashes on launch | Corrupt install or conflict | Check 4.1 |

---

*Version 1.0 | Carlton J. Burney | Review: Quarterly*
