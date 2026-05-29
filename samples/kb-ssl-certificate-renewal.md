# KB Article: SSL Certificate Renewal Process
**Category:** Network / Security
**Audience:** Level 1 / Level 2 Technicians
**Last Updated:** 2026-05-29
**Author:** Carlton J. Burney
**Review Cycle:** Quarterly

---

## Purpose

This article explains how to identify an expiring SSL certificate, notify the client, and initiate the renewal process. Following this procedure prevents client-facing outages caused by expired certificates.

---

## When to Use This Article

Use this article when:
- A monitoring alert fires for a domain with fewer than 30 days remaining on its SSL certificate
- A client reports a browser security warning on their website
- You are conducting a scheduled quarterly certificate audit

---

## Background

SSL certificates authenticate a website's identity and encrypt traffic between the browser and server. When a certificate expires, browsers display a security warning and block access. For business clients, this means lost transactions, damaged trust, and emergency support calls.

Most certificates are issued for 1-year or 2-year terms. Renewal should begin **at least 30 days before expiration** to allow time for validation, installation, and testing.

---

## Step 1 — Verify the Certificate Status

**Tool:** SSL Certificate Monitor (`ssl_cert_manager.py`) or browser inspection

**Browser method:**
1. Open the client's website in Chrome or Edge
2. Click the padlock icon in the address bar
3. Click **Connection is secure** → **Certificate is valid**
4. Note the **Valid to** date

**Tool method:**
```bash
python ssl_cert_manager.py clientdomain.com
```

Expected output for a certificate needing renewal:
```
🟡  clientdomain.com     22d  expires 2026-06-20
```

**What you're looking for:** Expiration date and days remaining.

---

## Step 2 — Check Who Issued the Certificate

On the certificate details screen, note:
- **Issued by** (the Certificate Authority — e.g., Let's Encrypt, DigiCert, Sectigo)
- **Subject Alternative Names** (other domains covered by the same cert)
- **Certificate type** (DV, OV, or EV)

This determines who handles the renewal and how long it takes:

| Certificate Type | Validation Time | Notes |
|-----------------|-----------------|-------|
| DV (Domain Validation) | Minutes to hours | Automated — fastest |
| OV (Organization Validation) | 1–3 business days | Requires org verification |
| EV (Extended Validation) | 3–7 business days | Requires legal verification |

---

## Step 3 — Notify the Client

Send the client notification using this template:

> **Subject:** Action Required — SSL Certificate Renewal for [domain]
>
> Hi [Client Name],
>
> Your SSL certificate for **[domain]** expires on **[date]** — [X] days from today.
>
> An expired SSL certificate will cause browsers to display a security warning and block access to your website.
>
> We recommend renewing immediately. Please reply to authorize us to proceed, or call us at [phone].
>
> [Your name] | [Company]

Log the notification in ConnectWise/ticketing system under the client account.

---

## Step 4 — Initiate Renewal

**For certificates managed through the hosting provider:**
1. Log into the client's hosting control panel (cPanel, Plesk, or provider dashboard)
2. Navigate to **SSL/TLS** or **Security** section
3. Locate the expiring certificate
4. Click **Renew** or **Reorder**
5. Follow the CA validation steps for the certificate type

**For Let's Encrypt (auto-renewal):**
1. Verify the auto-renewal cron job or Certbot is running:
   ```bash
   certbot renew --dry-run
   ```
2. If dry-run fails, run manually:
   ```bash
   certbot renew
   ```
3. Confirm the new expiration date after renewal

**For third-party CA (DigiCert, Sectigo, etc.):**
1. Log into the CA portal
2. Locate the certificate order
3. Click **Renew** and complete payment/validation
4. Download the new certificate files
5. Install on the web server (see server-specific installation guide)

---

## Step 5 — Verify the Renewal

After renewal and installation:

1. Clear your browser cache
2. Navigate to the client's website
3. Check the padlock — new expiration date should appear
4. Run the monitoring tool to confirm:
   ```bash
   python ssl_cert_manager.py clientdomain.com
   ```

Expected output after successful renewal:
```
✅  clientdomain.com     365d  expires 2027-05-29
```

---

## Step 6 — Close the Ticket

In the ticketing system:
1. Note the new expiration date
2. Set a reminder for 60 days before the new expiry
3. Attach any new certificate files to the client record
4. Update the client's asset inventory with the new cert details
5. Close the ticket

---

## Escalation Path

**Stop and escalate to Level 2 / senior tech if:**
- The domain is unreachable during the renewal process
- The CA requires additional business verification documents
- The certificate installation fails and the site goes down
- The client is an EV certificate holder and the renewal involves legal documentation

**Stop and escalate to management if:**
- The client has not authorized renewal and the certificate expires in fewer than 7 days
- You cannot identify who manages the domain registration or hosting

---

## Related Articles

- SSL Certificate Monitoring Tool — Setup and Usage
- Domain Registration Renewal Process
- Web Server Certificate Installation (Apache / Nginx / IIS)
- ConnectWise — Logging Client Notifications

---

*Version 1.0 | Carlton J. Burney | Review: Quarterly*
