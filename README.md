# Threat Intelligence & Response Using MISP and MITRE ATT&CK

A hands-on lab that builds a Threat Intelligence Platform (TIP) with **MISP**, maps threats to **MITRE ATT&CK**, and turns indicators (IOCs) into **Splunk** detections with response playbooks.

## Team

| Role | Name |
|------|------|
| Prepared by | Omar Osama Moghazi |
| Instructor | Abdelrahman Raslan |
| Track | SOC Diploma |

**Date:** December 2026

## Objective

Implement a TIP using MISP, integrate it with MITRE ATT&CK, and create a framework for monitoring and responding to cyber threats.

## Lab Environment

| Item | Value |
|------|-------|
| MISP | 2.5.53 (`misp-docker`) |
| SIEM | Splunk Enterprise 10.6 |
| Runtime | Docker Desktop on WSL 2 |
| Victim data | Simulated Sysmon-format events, host `WIN10-VICTIM` (`simulated=true`) |

## Architecture / Workflow

```
Threat feeds (CIRCL OSINT, Botvrij.eu, Feodo)
        |
        v
   MISP (ATT&CK galaxies, TLP taxonomies, Event 1)
        |  REST /attributes/restSearch (to_ids only)
        v
 Splunk lookup: misp_iocs
        |
        v
 3 correlation alerts (every 5 min, 30-min throttle)
        |
        v
 Playbook response  --->  Sightings sent back to MISP (/sightings/add)
```

## Repository Structure

```
.
├── README.md
├── rules/
│   ├── README.md                      # how to deploy the rules
│   └── splunk/
│       ├── phishing_ioc_dns.spl
│       ├── malware_hash_sysmon.spl
│       ├── c2_ioc_network.spl
│       └── savedsearches.conf         # all 3 alerts, ready to import
├── playbooks/
│   ├── phishing.md
│   └── malware_infection.md
├── mapping/
│   └── attack_mapping.md              # threat intelligence mapping document
└── docs/
    └── MISP_Lab_Walkthrough.pdf       # full step-by-step with screenshots
```

## Steps Summary

1. **Install Docker + WSL** (restart required).
2. **Deploy MISP** with `misp-docker` (use `http://localhost:8080` for the local lab, HTTPS needs a certificate).
3. **Load ATT&CK galaxies, taxonomies, warninglists and feeds.**
4. **Model the phishing campaign** as Event 1 (threat level High, TLP:AMBER, ATT&CK-tagged).
5. **Export IOCs to Splunk** as the `misp_iocs` lookup (6 indicators, `to_ids` only).
6. **Create 3 correlation alerts** (see `rules/`).
7. **Run the simulated attack** (6 attack events + 80 benign).
8. **Verify detections.**
9. **Close the loop** with sightings in MISP.

## Results

| Measure | Result |
|---------|--------|
| Feeds cached | 346,891 values from 3 feeds |
| Indicators exported | 6 |
| Alerts fired | 3 of 3 |
| Time to detect | 5 min 42 s |
| False positives | 0 |
| Sightings | 3 |

## Problems Met and Fixes

- WSL missing after Docker install: admin install + Windows restart.
- MISP nginx crash on HTTPS without certificate: used `http://localhost:8080`.
- URLhaus feed needs an abuse.ch API key: disabled, three other feeds used.
- Splunk REST parameter names differ from `savedsearches.conf`: mapped them.

## Known Limitations

- Alerts run every 5 minutes, so this is near-real-time, not real-time.
- MISP-side automated notifications (email/webhook on publish) are not configured in this lab.
- All victim activity is simulated; the EICAR hash is a harmless test file.

## Disclaimer

Educational lab only. All indicators use the `.test` TLD, a private IP, and the EICAR test hash.
