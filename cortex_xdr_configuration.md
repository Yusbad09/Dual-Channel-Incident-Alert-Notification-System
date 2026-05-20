# Cortex XDR — Notification Configuration Guide

This document describes the Cortex XDR configuration steps used to implement
the dual-channel alert notification system.

---

## 1. Define Custom Severity Threshold

Navigate to:
  Cortex XDR Console → Incidents → Incident Configuration → Severity Rules

Create a custom severity rule:

```
Rule Name    : SOC Critical Escalation
Condition    : Severity >= Critical
              AND Category IN [Malware, Lateral Movement, Credential Access,
                               Ransomware, Data Exfiltration, Privilege Escalation]
Action       : Trigger Notification Profile → SOC_DualChannel_Alert
Priority     : High (evaluated before default rules)
```

---

## 2. Configure SMTP Email Notification

Navigate to:
  Settings → Notifications → Email

```
Profile Name : SOC_Email_Alert
SMTP Server  : mail.yourdomain.com
SMTP Port    : 587 (TLS) or 465 (SSL)
From Address : xdr-alerts@yourdomain.com
Auth         : Username / App password (use dedicated service account)

Recipients:
  - on-call-engineer@yourdomain.com     # Primary on-call
  - soc-team@yourdomain.com             # SOC team distribution list
  - [gateway-number]@sms-gateway.com    # Email-to-SMS gateway address
```

Email body template fields to include:
  - ${incident.id}
  - ${incident.name}
  - ${incident.severity}
  - ${incident.category}
  - ${incident.hosts}
  - ${incident.creation_time}
  - ${incident.console_url}

---

## 3. Configure Email-to-SMS Gateway

Register your on-call engineer phone numbers with your SMS gateway provider.
Each registered number is assigned a unique gateway email address:

```
Format  : [phone_number]@gateway-domain.com
Example : 2348100005274@smsgateway.example.com
```

Add this gateway address as a recipient in the Cortex XDR email notification
profile (Step 2). The gateway will:
  1. Receive the email
  2. Extract the message body
  3. Condense to SMS character limit (160 chars)
  4. Deliver to the registered mobile number

---

## 4. Create Notification Action in Incident Rules

Navigate to:
  Incidents → Incident Configuration → Notification Rules

```
Rule Name    : Critical Incident Push Alert
Trigger      : Incident created OR severity escalated to Critical
Condition    : severity = Critical
Notification : SOC_Email_Alert (profile created in Step 2)
Cooldown     : 5 minutes (prevent duplicate alerts for same incident)
```

---

## 5. Test the Configuration

### Test email delivery:
Send a test notification from the Cortex XDR notification settings page
and confirm receipt in the engineer's inbox.

### Test SMS delivery:
Confirm the email-to-SMS gateway forwards correctly by sending a test
email directly to the gateway address and verifying SMS receipt.

### Test end-to-end:
Trigger a test incident in Cortex XDR above the severity threshold and
confirm both email and SMS are received within 60 seconds.

---

## 6. Threshold Tuning Log

| Date | Change Made | Reason |
|------|-------------|--------|
| Week 1 | Threshold set to High + Critical | Initial deployment |
| Week 2 | Threshold raised to Critical only | High severity too noisy, alert fatigue risk |
| Week 3 | Added 5-minute cooldown | Duplicate SMS on same incident |
| Week 4 | Added category filter | Reduced false positives from recon activity |

> Document your own tuning iterations here as you refine the configuration.
