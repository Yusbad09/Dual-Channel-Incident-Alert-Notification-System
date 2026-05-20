# On-Call Engineer Response Checklist

Triggered when a Critical alert SMS/email is received.
Complete each step in order and document actions taken.

---

## Upon Receiving Alert

- [ ] Note the time SMS/email was received
- [ ] Log in to Cortex XDR console immediately
- [ ] Locate the incident using the Incident ID in the alert

---

## Initial Triage (First 5 Minutes)

- [ ] Review incident severity, category, and affected host(s)
- [ ] Check if the alert is a true positive or false positive
- [ ] Review the alert timeline and related events in XDR
- [ ] Cross-reference with Wazuh SIEM for additional context
- [ ] Check if the affected host is critical (server, DC, gateway)

---

## Containment Decision

**If confirmed malicious:**
- [ ] Isolate the affected host via Cortex XDR (Respond → Isolate Endpoint)
- [ ] Block associated malicious IPs/domains on Palo Alto firewall
- [ ] Notify SOC lead and escalate per IR playbook
- [ ] Begin evidence collection (memory dump, logs)

**If false positive:**
- [ ] Mark incident as false positive in Cortex XDR
- [ ] Document the false positive trigger for threshold tuning
- [ ] No further action required

---

## Documentation

- [ ] Record MTTD (time from incident creation to detection)
- [ ] Record MTTR (time from detection to containment)
- [ ] Update incident ticket with actions taken
- [ ] Flag threshold tuning recommendation if applicable

---

## Severity Reference

| Severity | Expected Response Time | Notification Channel |
|----------|----------------------|---------------------|
| Critical | Immediate (< 5 min) | Email + SMS |
| High | Within 15 minutes | Email only |
| Medium | Within 1 hour | Dashboard |
| Low | Next shift review | Dashboard |
| Info | As needed | Dashboard |
