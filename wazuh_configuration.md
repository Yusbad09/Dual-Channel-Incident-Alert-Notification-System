# Wazuh SIEM — Complementary Configuration Guide

This document describes the Wazuh SIEM configuration used alongside
Cortex XDR in the dual-channel alert notification system.

---

## Role of Wazuh in This Implementation

Wazuh served as the primary log correlation and rule-based detection engine,
providing:
  - Centralised log collection from all endpoints and network devices
  - Rule-based alert generation (custom and built-in rules)
  - Integration with Cortex XDR for unified incident visibility
  - Additional context for analyst triage

---

## 1. Custom Alert Rules for Critical Incidents

Location: /var/ossec/etc/rules/local_rules.xml

```xml
<!-- Custom rules for high-priority incident detection -->
<group name="soc_critical_alerts">

  <!-- Brute force detection — multiple failed logins -->
  <rule id="100001" level="12" frequency="10" timeframe="60">
    <if_matched_sid>5503</if_matched_sid>
    <description>Brute force attack detected — 10+ failed logins in 60s</description>
    <group>authentication_failures,brute_force</group>
  </rule>

  <!-- Privilege escalation attempt -->
  <rule id="100002" level="13">
    <if_sid>5402</if_sid>
    <match>sudo</match>
    <regex>authentication failure</regex>
    <description>Privilege escalation attempt detected</description>
    <group>privilege_escalation</group>
  </rule>

  <!-- Suspicious outbound connection -->
  <rule id="100003" level="12">
    <if_sid>4100</if_sid>
    <match>OUTBOUND</match>
    <description>Suspicious outbound connection to untrusted IP</description>
    <group>network_anomaly</group>
  </rule>

  <!-- Malware/ransomware indicators -->
  <rule id="100004" level="15">
    <if_sid>554</if_sid>
    <match>.encrypted|.locked|ransom</match>
    <description>Possible ransomware activity detected</description>
    <group>malware,ransomware</group>
  </rule>

</group>
```

> Rules at level 12+ are treated as high severity.
> Rules at level 15 are critical and trigger immediate escalation.

---

## 2. Email Notification Configuration

Location: /var/ossec/etc/ossec.conf

```xml
<ossec_config>

  <global>
    <email_notification>yes</email_notification>
    <email_from>wazuh-alerts@yourdomain.com</email_from>
    <email_to>soc-team@yourdomain.com</email_to>
    <smtp_server>mail.yourdomain.com</smtp_server>
  </global>

  <!-- Alert email threshold — only send email for level 12+ -->
  <alerts>
    <email_alert_level>12</email_alert_level>
    <log_alert_level>3</log_alert_level>
  </alerts>

</ossec_config>
```

---

## 3. Integration with Cortex XDR

Wazuh forwards alerts to Cortex XDR via syslog integration,
enriching the XDR incident view with SIEM correlation data:

```xml
<!-- Syslog forwarding to Cortex XDR -->
<syslog_output>
  <level>9</level>
  <server>CORTEX_XDR_SYSLOG_COLLECTOR_IP</server>
  <port>514</port>
  <format>default</format>
</syslog_output>
```

---

## 4. Verifying Alert Pipeline

```bash
# Test a rule manually
/var/ossec/bin/ossec-logtest

# Check active alerts
tail -f /var/ossec/logs/alerts/alerts.log

# Verify email notification is firing
grep "email" /var/ossec/logs/ossec.log | tail -20
```
