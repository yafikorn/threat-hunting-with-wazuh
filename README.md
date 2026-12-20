# Threat Hunting with Wazuh — Lab TH-RW-01

![Wazuh](https://img.shields.io/badge/Wazuh-5.0-blue?logo=wazuh&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)
![Linux](https://img.shields.io/badge/Linux-Ubuntu_24.04-yellow?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Decision-NO--GO-critical)
![License](https://img.shields.io/badge/License-MIT-green)

Hands-on threat hunting exercise using Wazuh 5.0 against three Linux VMs.
The workflow covers SSH journal triage, OSINT on ransomware indicators,
Wazuh Discover correlation, MITRE ATT&CK mapping, and a recovery decision.

## Environment
- 3 Linux VMs (Ubuntu 24.04 LTS) with Wazuh agent 5.0
- Wazuh Dashboard (Discover) — tenant `th-lab`
- Lab scenario `TH-RW-01 Live`, run window 2026-12-19 18:19–18:21 UTC
- All events labeled `exercise=simulation`

> Note: internal IPs, Run ID, and tenant are sanitized in this repo.

## What I Did
1. **SSH triage** — pulled `journalctl --utc -t th-rw-live` on all three VMs,
   recorded UTC source timestamps and event IDs (L01–L18).
2. **OSINT** — searched `.akira` and `akira_readme.txt` against official
   CISA/FBI advisories (AA24-109A, updated 2025-11-13).
3. **Wazuh Discover** — reproduced the 18 events via DQL queries Q1–Q7,
   correlated sessions, cross-host IPs, backup/restore state, and ATT&CK tags.
4. **Decision** — evaluated recovery readiness and produced a **NO-GO** report.

## Key Findings
- **Client 01** — file change anomaly, Akira-like artifacts, encryption impact,
  host isolation recorded at `18:19:10 UTC` (L07).
- **Client 02** — session `S-LIVE-72` (account `svc_archive`) performed writes
  outside ticket `CRQ-LIVE-08` (read-only), remained open at handover (L15).
- **Client 03** — network discovery (L09), sensor coverage gap (L13, partial),
  IP binding verified (L17).

## Recovery Decision
**NO-GO.** Hold recovery until:
- session `S-LIVE-72` is closed and account access reviewed,
- Client 03 endpoint coverage is restored,
- backup `RP-LIVE-A` integrity is fixed / `RP-LIVE-B` passes full restore.

## MITRE ATT&CK
| VM | Event | Technique |
|---|---|---|
| client-01 | L06 | T1486 Data Encrypted for Impact |
| client-02 | L12 | T1078 Valid Accounts |
| client-03 | L09 | T1046 Network Service Discovery |

## Repo Structure
- `lab-th-rw-01/no-go-report.md` — final analysis and decision
- `lab-th-rw-01/timeline.md` — UTC event timeline from journal
- `lab-th-rw-01/wazuh-queries.md` — Q1–Q7 queries and results
- `lab-th-rw-01/attck-mapping.md` — technique mapping with evidence
- `lab-th-rw-01/screenshots/` — Discover and journal evidence
- `certificates/` — completion certificate
- `workshop-notes/summary.md` — personal notes

## Certificate
[WSIDN-6465392185](certificates/certificate-WSIDN-6465392185.pdf)

## Credit
Workshop "Using Wazuh for Threat Hunting" by ID-Networkers (IDN.ID).