# Elastic SIEM Deployment & Detection

End-to-end deployment of an Elastic SIEM in a home SOC lab — from 
infrastructure setup through log ingestion to a working detection rule, 
validated by simulating the attack it targets.

---

## Objective

Build a centralized logging pipeline across a Windows domain and engineer 
a detection rule that catches a Windows brute-force attack (failed logons, 
Event ID 4625) in near real time.

---

## Environment

| Component | Detail |
|-----------|--------|
| SIEM | Elasticsearch + Kibana 9.5 |
| Agent management | Elastic Fleet |
| Endpoints | Windows Server 2022 (PDC, ADC) + Windows 11 clients (PC-01/02/03) |
| Host platform | VMware Workstation |

---

## 1. Infrastructure

Elasticsearch and Kibana were deployed on an Ubuntu Server VM. Both 
services were confirmed active and enabled through `systemctl` before 
any agents were connected — a stable core comes first.

![Services running](01-services-status.png)

Elasticsearch active, Kibana active — the foundation the rest of the 
pipeline depends on.

---

## 2. Endpoint Visibility

Elastic Fleet was used for centralized agent management. Elastic Agents 
were deployed across the domain — both domain controllers and all client 
machines — and enrolled under Fleet-managed policies.

![Fleet agents](02-fleet-agents.png)

All six agents reporting **Healthy**, ingesting the `system.security` 
data stream. Centralized management means adding a log source later is a 
policy change, not a per-host reinstall.

---

## 3. Log Ingestion Confirmed

Before writing any detection, I confirmed the target telemetry was 
actually arriving. Filtering Discover for `event.code: "4625"` (failed 
logon) returned live events from the endpoints.

![Discover events](03-discover-events.png)

This step matters: a rule that never fires is indistinguishable from a 
rule with no data behind it. Confirming ingestion first separates a 
detection problem from a data problem.

---

## 4. Detection Engineering

Rather than rely only on prebuilt rules, I engineered a custom detection 
for brute-force / password-spraying activity.

**Rule type:** Threshold
**Logic:**

event.code : "4625"

grouped by target username and source, alerting when failed attempts 
cross a threshold in a short window.

A single failed logon is normal — users mistype passwords. The signal is 
*volume*: many failures against one account in a short time. That is why 
this is a threshold rule, not a single-event match.

> Source note: authentication events (4625) come from the Windows Security 
> log, not Sysmon — Sysmon does not cover logon activity.

---

## 5. Validation

I validated the rule by reproducing the attack: multiple consecutive 
failed logons against the `basel` and `mostafa` accounts.

![Detection alert](04-detection-alert.png)

The rule fired, generating an alert (Risk Score 72) that correctly 
identified the targeted account and the failure count. Pipeline confirmed 
end to end — from endpoint event generation to central alerting.

---

## Outcome

A working SIEM pipeline, proven from log source to alert:

Windows endpoint → Elastic Agent → Elasticsearch → Kibana rule → Alert


## Next steps

- Correlation rules spanning multiple log sources
- Wazuh integration for active response
- Broader detection coverage mapped to MITRE ATT&CK 
  (see [detection-rules](https://github.com/basellmostaffa/detection-rules))

---

**Basel Mostafa** · SOC Analyst Candidate · [LinkedIn](https://linkedin.com/in/baselmostafa)
