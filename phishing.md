# Playbook: Phishing (Spearphishing Link)

**ATT&CK:** T1566.002 | **Trigger:** `MISP - Phishing IOC match (DNS)` | **Severity:** Critical

## 1. Detection
- Alert fires when a host resolves a domain listed in MISP (`to_ids`).
- Record: host, user, queried domain, MISP event ID, TLP.

## 2. Analysis
1. Open the MISP event from the alert's `event_id`; review related attributes (URL, sender, subject).
2. In Splunk, find all hosts that queried the domain in the last 7 days.
3. Find the delivery email in the mail gateway (sender, recipients, who clicked).
4. Check whether a download followed the DNS query (file creation, browser child process).
5. Escalate to the Malware playbook if an executable ran.

## 3. Containment
- Block the domain at DNS/proxy/firewall.
- Quarantine the email from all mailboxes and block the sender.
- Reset passwords and revoke sessions for any user who submitted credentials.
- Isolate hosts with signs of execution.

## 4. Eradication and Recovery
- Remove downloaded files; scan affected hosts.
- Restore access once clean; keep the block in place.

## 5. Post-Incident
- Add a sighting in MISP (`POST /sightings/add`).
- Add new IOCs found during analysis to the MISP event.
- Run a short awareness reminder for targeted users.
