# Wazuh Discover Queries — TH-RW-01 Live

Base filter:
event.dataset: "th-rw-live" AND message: "<run-id>"

| Q | Filter | Result | Screenshot |
|---|---|---|---|
| Q1 | + wazuh.protocol.location: "journald" | 18/18 | q1-ingest.png |
| Q2 | + wazuh.agent.name: "client-01" | 6/6 | q2-containment.png |
| Q3 | + client-02 + svc_archive / S-LIVE-72 | 5/5 | q3-session.png |
| Q4 | + RP-LIVE-A / RP-LIVE-B | 3/3 | q4-restore.png |
| Q5 | + message: "172.23.2.64" | 5/5 | q5-ip.png |
| Q6 | event.code L05/L09/L13/L17 | 4/4 | q6-coverage.png |
| Q7 | event.code L06/L09/L12 | 3/3 | q7-attck.png |

Note: `@timestamp` reflects ingestion time; ordering uses journal source time.