# Threat Intelligence Mapping (MISP Event 1)

**Event:** Phishing campaign leading to malware execution and C2
**Threat level:** High | **TLP:** AMBER | **Status:** Published

## ATT&CK Mapping

| Tactic | Technique | ID | Evidence in lab |
|--------|-----------|----|-----------------|
| Initial Access | Phishing: Spearphishing Link | T1566.002 | Link `http://invoice-portal.lab-phish.test/inv.zip`, sender `billing@lab-phish.test` |
| Execution | User Execution: Malicious File | T1204.002 | `invoice.exe` (EICAR test hash) |
| Command and Control | Application Layer Protocol: Web Protocols | T1071.001 | Connection to `192.168.56.100` |

## IOC to Detection Mapping

| IOC | Type | Category | Detection rule |
|-----|------|----------|----------------|
| `invoice-portal.lab-phish.test` | domain | Network activity | MISP - Phishing IOC match (DNS) |
| `http://invoice-portal.lab-phish.test/inv.zip` | url | Network activity | Reference only (no URL log source) |
| `invoice.exe` | filename | Payload delivery | Context for hash rule |
| `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f` | sha256 | Payload delivery | MISP - Malware hash match (Sysmon) |
| `192.168.56.100` | ip-dst | Network activity | MISP - C2 IOC match |
| `billing@lab-phish.test` | email-src | Payload delivery | Not a log detection in this lab |

## Attack Timeline (simulated, UTC)

| Time | Event |
|------|-------|
| 18:59:18 | DNS query for `invoice-portal.lab-phish.test` |
| 18:59:58 | `invoice.exe` runs (EICAR hash) |
| after 18:59:58 | Connection to `192.168.56.100` |
| 19:05:00 | All 3 alerts fire (5 min 42 s to detect) |
| 19:20:00 | Throttled repeat |
