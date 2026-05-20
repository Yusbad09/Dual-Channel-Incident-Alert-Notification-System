# 🚨 Dual-Channel Incident Alert Notification System
### Cortex XDR + Wazuh SIEM → Email + SMS

A two-way incident alert notification system implemented in a live enterprise SOC environment to ensure critical security incidents are never missed — regardless of whether an analyst is actively monitoring the SIEM dashboard.

---

## 🧠 Background & Problem Statement

During active SOC operations at Galaxy Backbone Limited, a security incident bypassed detection controls and caused measurable damage before it was identified and resolved. Root cause analysis revealed the alert had been generated correctly by the security platform — but was **missed by the analyst on shift** due to dashboard fatigue and alert volume.

This identified a critical gap: the organisation was entirely dependent on analysts actively watching screens to catch incidents. There was no **push notification** mechanism to reach engineers directly when a high-severity event occurred.

### The Solution

A dual-channel alert notification pipeline was designed and implemented, leveraging existing capabilities within **Palo Alto Cortex XDR** combined with an **email-to-SMS gateway** to push incident alerts directly to on-call engineers via both **email and SMS** — simultaneously, the moment a custom severity threshold is breached.

---

## 📈 Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Mean Time to Detect (MTTD) | ~12 minutes | Near real-time | **~97% reduction** |
| Mean Time to Respond (MTTR) | ~12 minutes | Near real-time | **~97% reduction** |
| Missed critical alerts | Recurring | Eliminated | **100% reduction** |
| Engineer notification method | Dashboard only | Email + SMS push | **Active + Passive** |

> The implementation reduced average MTTD and MTTR by approximately 12 minutes — a ~97% improvement over baseline — directly improving the organisation's security posture and SOC efficiency.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     DETECTION LAYER                             │
│                                                                 │
│   Wazuh SIEM                    Palo Alto Cortex XDR            │
│   (Log correlation,             (EDR, threat intelligence,      │
│    rule-based detection)         behavioural analytics)         │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │  Incident created / threshold breached
                         │  (Custom severity level defined)
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                  CORTEX XDR ALERT ENGINE                        │
│                                                                 │
│   • Custom severity threshold configured                        │
│   • Notification action triggered on match                      │
│   • Incident details packaged (type, severity, host, time)      │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │  SMTP / Email notification
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    EMAIL NOTIFICATION                           │
│                                                                 │
│   To : on-call-engineer@galaxybackbone.com.ng                   │
│   CC : soc-team@galaxybackbone.com.ng                           │
│   Subject: [CRITICAL] Cortex XDR Alert — <Incident Name>        │
└──────────────┬──────────────────────────────────────────────────┘
               │
               │  Forwarded via Email-to-SMS Gateway
               ▼
┌─────────────────────────────────────────────────────────────────┐
│                   SMS NOTIFICATION                              │
│                                                                 │
│   Delivered to: On-call engineer's mobile phone                 │
│   Format: Condensed alert summary (sender, severity, host)      │
│   Latency: < 60 seconds from incident creation                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Implementation Components

### 1. Cortex XDR — Custom Severity Threshold

A custom alert severity threshold was defined within Cortex XDR's alert management configuration to filter signal from noise:

- Alerts below the threshold → logged, visible on dashboard only
- Alerts at or above the threshold → trigger the notification pipeline immediately

This threshold was tuned iteratively based on historical incident data to minimise false positives while ensuring zero missed critical alerts.

### 2. Cortex XDR — Notification Action

Cortex XDR's built-in notification engine was configured to:

- Fire on incidents matching the custom severity threshold
- Send a structured email containing:
  - Incident ID and name
  - Severity level
  - Affected host(s) and IP address(es)
  - Detection timestamp
  - Alert source and category
  - Direct link to the incident in the XDR console

### 3. Email-to-SMS Gateway

The notification email is addressed to a gateway address that converts the email body to an SMS message and delivers it to the on-call engineer's registered mobile number.

**Why this approach:**
- No additional API integration required
- Works with any SMS-capable mobile number
- Leverages existing email infrastructure
- Reliable delivery independent of internet connectivity on the engineer's device

### 4. Wazuh SIEM — Complementary Monitoring

Wazuh SIEM continued to serve as the primary log correlation and rule-based detection engine, feeding events into Cortex XDR's unified incident view and providing additional context for triage.

---

## 🔔 Alert Flow — Step by Step

```
1. Wazuh / Cortex XDR detects anomalous activity
        │
2. Incident is created and severity is scored
        │
3. Severity checked against custom threshold
        │
        ├── Below threshold → Dashboard alert only
        │
        └── At or above threshold → Notification pipeline fires
                │
                ├── Email sent to on-call engineer (full details)
                │
                └── Email-to-SMS gateway converts and delivers SMS
                        │
                        └── Engineer receives SMS within ~60 seconds
                                │
                                └── Engineer acknowledges and begins triage
```

---

## 📋 Alert Email Template

```
Subject: [CRITICAL] Cortex XDR Incident Alert — Possible Lateral Movement

────────────────────────────────────────────
 SECURITY INCIDENT NOTIFICATION
 Palo Alto Cortex XDR — Galaxy Backbone SOC
────────────────────────────────────────────

Incident ID   : INC-20240318-0042
Severity      : CRITICAL
Category      : Lateral Movement
Affected Host : GBB-WKS-042 (10.0.14.22)
Detected At   : 2024-03-18 02:47:13 WAT
Alert Source  : Cortex XDR Behavioural Analytics

Description:
Suspicious process execution detected on GBB-WKS-042 consistent
with credential dumping activity. Process attempted to access
LSASS memory. Immediate investigation recommended.

Action Required:
→ Log in to Cortex XDR console to review full incident details
→ Isolate host if confirmed malicious
→ Escalate per IR playbook if needed

Console Link  : https://your-xdr-instance.xdr.us.paloaltonetworks.com
────────────────────────────────────────────
```

---

## 📱 SMS Format (Gateway Condensed Output)

```
[CRITICAL] XDR Alert: Lateral Movement | Host: GBB-WKS-042
(10.0.14.22) | 02:47 WAT | Check email for details.
```

---

## 🎯 Threshold Configuration Rationale

| Severity Level | Notification Action | Rationale |
|---|---|---|
| Informational | None | Too noisy for push alerts |
| Low | None | Handled during normal shift review |
| Medium | None | Logged, reviewed at next opportunity |
| High | Email only | Engineer alerted, not urgent enough for SMS |
| Critical | Email + SMS | Immediate push to on-call engineer |

> The threshold was refined over several weeks of tuning. Initially High severity triggered SMS, but the false positive rate led to alert fatigue. Final configuration — Critical only for SMS — struck the right balance.

---

## 📌 Real-World Context

Implemented at **Galaxy Backbone Limited**, a major Nigerian government ICT infrastructure provider, managing network security for multiple federal government agencies. The system was deployed across a SOC environment monitoring 500+ endpoints and multiple network segments.

The project was driven directly by a post-incident review following a security event that caused organisational damage before detection — making the business case straightforward and the implementation a priority.

---

## 🔑 Key Lessons Learned

- **Alert fatigue is a system design problem**, not a people problem — the fix was architectural, not procedural
- Tuning the severity threshold took longer than the implementation itself — getting signal-to-noise right is critical
- Email-to-SMS gateways are a pragmatic, resilient solution in environments where direct API access to SMS providers is restricted or unreliable
- Documenting MTTD/MTTR before and after is essential — without baseline metrics the impact cannot be measured or communicated

---

## 🛡️ Related Skills

`Palo Alto Cortex XDR` · `Wazuh SIEM` · `SOC Operations` · `Incident Response` · `Threat Detection` · `Alert Management` · `Security Automation` · `MTTD/MTTR Optimisation` · `Email Notification Systems`

---

## 👤 Author

**Yusuf Akinkunmi Badrudeen**
Cybersecurity & Cloud Security Engineer
[LinkedIn](https://www.linkedin.com/in/badrudeen-yusuf-akinkunmi-6692b819b/) · [Portfolio](https://yusbad09.github.io/)
