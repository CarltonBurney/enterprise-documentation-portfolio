# SOP: New User Onboarding — Microsoft 365
**Document Type:** Standard Operating Procedure
**Category:** Identity & Access Management
**Audience:** IT Help Desk / Level 1 Technicians
**Last Updated:** 2026-05-29
**Author:** Carlton J. Burney
**Review Cycle:** Quarterly
**Estimated Completion Time:** 25–40 minutes per user

---

## Purpose

This SOP defines the standard process for provisioning a new employee in Microsoft 365. Following this procedure ensures the new user has the correct licenses, access, and configuration on their first day — with no missed steps, no security gaps, and no callbacks.

---

## Scope

This procedure applies to all new full-time employees and contractors requiring Microsoft 365 access. Variations for privileged accounts (IT staff, managers) are noted where applicable.

---

## Before You Begin

**Required information from HR or the hiring manager:**
- [ ] Full legal name (first, last)
- [ ] Job title and department
- [ ] Manager's name
- [ ] Start date
- [ ] Work location (on-site, remote, or hybrid)
- [ ] Microsoft 365 license type required (Business Basic, Business Standard, E3, E5)
- [ ] Distribution groups or shared mailboxes to add
- [ ] Any special application access needed (Power BI, Visio, Project, etc.)

**Required access for the technician:**
- [ ] Microsoft Entra ID (Azure AD) admin access
- [ ] Microsoft 365 Admin Center access
- [ ] Company naming convention reference

---

## Step 1 — Create the User Account in Entra ID

1. Navigate to **Microsoft 365 Admin Center** → **Users** → **Active Users** → **Add a user**
2. Enter the user's information:
   - **First name / Last name:** from HR intake
   - **Display name:** First Last (e.g., Carlton Burney)
   - **Username:** follow company naming convention
     - Common formats: first.last@domain.com | flast@domain.com | firstl@domain.com
3. Set a temporary password — do **not** use the user's name or birth year
4. Check **Require this user to change their password when they first sign in**
5. Confirm the **Usage location** is set to **United States** (required for license assignment)

**Expected result:** User account appears in Active Users list with status "Licensed: No"

---

## Step 2 — Assign the Microsoft 365 License

1. Click the new user's name → **Licenses and apps** tab
2. Select the appropriate license from the HR intake form
3. Expand **Apps** and confirm the required apps are enabled
4. Click **Save changes**

**Expected result:** License status updates to the assigned plan. Allow 5–10 minutes for provisioning to complete before proceeding.

**Note:** If the license type is not available, stop and contact the billing admin before proceeding. Do not assign a higher-tier license without authorization.

---

## Step 3 — Configure the Mailbox

1. Navigate to **Exchange Admin Center** → **Recipients** → **Mailboxes**
2. Locate the new user — allow up to 10 minutes after license assignment for the mailbox to appear
3. Click the user → **Mailbox** tab → confirm display name and email address are correct
4. Set **Time zone** to the user's work location time zone
5. If the user needs a shared mailbox, add them under **Mailbox delegation** → **Full Access** and **Send As**

---

## Step 4 — Add to Distribution Groups and Teams

**Distribution groups:**
1. Navigate to **Microsoft 365 Admin Center** → **Groups**
2. Add the user to all required groups from the HR intake form
3. Confirm group membership by checking the Groups tab on the user's profile

**Microsoft Teams:**
1. Open **Microsoft Teams Admin Center** → **Users** → locate the new user
2. Add to relevant Teams channels as specified in the intake form
3. Confirm the user appears as a member in each Team

---

## Step 5 — Set Up Multi-Factor Authentication (MFA)

MFA is required for all accounts. Do not skip this step.

1. Navigate to **Microsoft Entra ID** → **Users** → select the new user
2. Click **Authentication methods** → **+ Add authentication method**
3. Add **Microsoft Authenticator** as the primary method
4. Send the user setup instructions via email before their start date

**If the user will not have access to a personal phone:**
- Configure an alternate method (hardware token or office phone)
- Escalate to the security team if neither option is available

**Expected result:** MFA status shows "Registered" for at least one method.

---

## Step 6 — Conditional Access and Security Baseline

1. Confirm the user's account falls under the correct **Conditional Access policy** for their role
2. For remote users, confirm the device compliance policy is in place
3. If the user is in IT or has admin privileges, apply the **Privileged Access policy** — this requires a separate admin account, not the standard user account
4. Log the security baseline applied to the user's account in the ticketing system

---

## Step 7 — Provision Additional Applications

For any application listed on the HR intake form beyond core M365:

| Application | Where to Provision |
|-------------|-------------------|
| Power BI Pro | M365 Admin Center → Licenses |
| Visio / Project | M365 Admin Center → Licenses |
| SharePoint site access | SharePoint Admin Center → Sites |
| Internal Line-of-Business apps | Application admin / vendor portal |
| VPN access | Network team / VPN admin |

Document every application provisioned in the ticket.

---

## Step 8 — Send Welcome Information to the New User

Send the following to the new user's **personal email** (not the new work email, which they may not be able to access yet):

> **Subject:** Your [Company] Microsoft 365 Account — Setup Instructions
>
> Welcome to [Company]. Your Microsoft 365 account is ready.
>
> **Username:** [username]@[domain].com
> **Temporary Password:** [password]
>
> On first login you will be prompted to change your password and set up Microsoft Authenticator for two-factor authentication.
>
> Download the Microsoft Authenticator app before your start date.
>
> If you have questions before your start date, contact IT at [phone/email].

---

## Step 9 — Document and Close

In the ticketing system:
1. Log all accounts created, licenses assigned, groups added, and applications provisioned
2. Note any deviations from this SOP and why
3. Set a 30-day follow-up reminder to confirm the user is active and no access adjustments are needed
4. Close the ticket

---

## Escalation Path

**Stop and escalate to senior IT or security team if:**
- The user requires admin or privileged access beyond their stated role
- MFA cannot be configured before the start date
- The requested license type is unavailable or over budget
- The user's department or role requires access to sensitive data (HIPAA, PII, financial records) that requires additional review

---

## Checklist Summary

- [ ] Account created in Entra ID with correct naming convention
- [ ] License assigned and confirmed
- [ ] Mailbox configured with correct time zone
- [ ] Distribution groups and Teams channels added
- [ ] MFA configured and confirmed
- [ ] Conditional Access policy applied
- [ ] Additional applications provisioned per intake form
- [ ] Welcome email sent to personal address
- [ ] Ticket documented and closed

---

*Version 1.0 | Carlton J. Burney | Review: Quarterly*
