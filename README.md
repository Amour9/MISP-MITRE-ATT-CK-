# Project 2 – Threat Intelligence and Response Using MISP and MITRE ATT&CK

| | |
|---|---|
| **Student** | Omar Osama Moghazi |
| **Course / Track** | SOC Diploma |
| **Instructor** | Abdelrahman Raslan |
| **Lab date** | 2026-12-03 (document dated December 2026) |

## Objective

Implement a Threat Intelligence Platform (TIP) with **MISP**, map threats to **MITRE ATT&CK**, and turn the indicators into **SIEM** detections that fire on simulated victim activity.

The original assignment is in [requirements.jpg](requirements.jpg).

## Tools

- MISP 2.5.53 (misp-docker)
- MITRE ATT&CK (loaded as MISP galaxies)
- Splunk Enterprise 10.6 (SIEM)
- Docker Desktop on WSL 2 (Windows host)

## Lab Set-up

| Item | Value |
|---|---|
| Objective | Build a threat-intelligence platform, tag threats with ATT&CK, and turn indicators into SIEM detections |
| Platform | MISP 2.5.53 (misp-docker) and Splunk Enterprise 10.6, both in Docker Desktop on WSL 2 |
| Victim data | Simulated Sysmon-format events for host `WIN10-VICTIM` (`simulated=true`) |

## Walkthrough

### Step 1 – Install Docker and WSL

Goal: prepare the host to run the containers.

```powershell
winget install Docker.DockerDesktop
wsl --install --no-distribution   # + one Windows restart
```

Result: Docker engine 29.10 running with about 8 GB of memory for containers. WSL needed a restart and a second install step before Docker could start.

### Step 2 – Deploy MISP

Goal: run MISP from the official images.

```bash
git clone https://github.com/MISP/misp-docker
docker compose pull && docker compose up -d
```

Result: all MISP containers healthy. The web front end first failed with `BASE_URL starts with https:// but SSL certificate is NOT present`. It was fixed by using `http://localhost:8080` for this local lab.

### Step 3 – Load ATT&CK, taxonomies and feeds

Goal: give MISP context and outside intelligence.

```bash
python misp_setup.py   # galaxies, taxonomies, warninglists, feeds
```

Result: MITRE ATT&CK galaxies and the TLP / PAP / admiralty taxonomies are enabled. Feeds cached: CIRCL OSINT 318,544 values, Botvrij.eu 28,342 values, Feodo 5 values. URLhaus failed (it needs an abuse.ch API key) and was disabled.

![MISP with galaxies loaded](screenshots/01-misp-galaxies-loaded.png)

*Figure 1: MISP with galaxies loaded*

![Feeds](screenshots/02-misp-feeds.png)

*Figure 2: Feeds*

### Step 4 – Model the phishing campaign

Goal: create an ATT&CK-tagged event.

```bash
python create_lab_event.py   # event 1, 7 attributes, published
```

Result: event 1 published with threat level High and TLP:AMBER. Attributes are tagged `T1566.002`, `T1204.002` and `T1071.001`.

![ATT&CK matrix of event 1](screenshots/03-attack-matrix-event1.png)

*Figure 3: ATT&CK matrix of event 1*

### Step 5 – Export indicators to Splunk

Goal: feed MISP indicators to the SIEM.

```bash
python misp_to_splunk.py --out misp_iocs.csv   # REST /attributes/restSearch, to_ids only
```

Result: 6 indicators written to the lookup `misp_iocs`. The `email-subject` type is not a detection type, so it was not used.

![MISP lookup in Splunk](screenshots/04-misp-lookup-in-splunk.png)

*Figure 4: MISP lookup in Splunk*

### Step 6 – Create the correlation alerts

Goal: match logs against the indicators.

```bash
python splunk_setup.py   # 3 alerts, every 5 min, 30-min throttle
```

Result: the first attempt failed with `counttype not supported` because the REST names differ from `savedsearches.conf`. I mapped the names and the three alerts were created.

![Alerts](screenshots/05-splunk-alerts.png)

*Figure 5: Alerts*

### Step 7 – Run the simulated attack

Goal: generate victim activity.

```bash
python sim_victim_events.py   # 6 attack events + 80 benign events
```

Result: attack chain:
- DNS query for `invoice-portal.lab-phish.test` at 18:59:18 UTC
- `invoice.exe` with the EICAR hash at 18:59:58
- connection to `192.168.56.100`

### Step 8 – Check the detections

Goal: confirm each alert matched the right event.

Saved searches: *Phishing IOC match*, *Malware hash match*, *C2 IOC match*.

Result: all three fired at 19:05:00 UTC. Time to detect was 5 min 42 s. The scheduler log shows 0 results at 19:10 and 19:15 (no false positives) and a throttled repeat at 19:20.

![Triggered alerts](screenshots/06-triggered-alerts.png)

*Figure 6: Triggered alerts*

![Malware hash match result](screenshots/07-malware-hash-match.png)

*Figure 7: Malware hash match result*

### Step 9 – Close the loop

Goal: record that the indicators were seen.

```
POST /sightings/add   (domain, sha256, ip-dst)
```

Result: three sightings recorded in MISP with source `Splunk lab alert`.

![Sightings](screenshots/08-misp-sightings.png)

*Figure 8: Sightings*

## Results Summary

| Measure | Result |
|---|---|
| Feeds cached | 346,891 values from 3 feeds |
| Indicators exported | 6 |
| Alerts fired | 3 of 3 |
| Time to detect | 5 min 42 s |
| False positives | 0 |
| Sightings | 3 |

## Problems Met and How They Were Solved

- **WSL missing after Docker install** → admin install and a Windows restart.
- **MISP nginx crash on HTTPS without a certificate** → used `http://localhost:8080`.
- **URLhaus feed needs an API key** → feed disabled; three other feeds used.
- **Splunk REST parameter names** → mapped from `savedsearches.conf` names.
- **Splunk tour pop-ups covered screenshots** → dismissed before capture.

## Repository Structure

```
.
├── README.md
├── requirements.jpg
└── screenshots/
    ├── 01-misp-galaxies-loaded.png
    ├── 02-misp-feeds.png
    ├── 03-attack-matrix-event1.png
    ├── 04-misp-lookup-in-splunk.png
    ├── 05-splunk-alerts.png
    ├── 06-triggered-alerts.png
    ├── 07-malware-hash-match.png
    └── 08-misp-sightings.png
```
