# Timeline (source time, UTC)

| Time | Host | ID | Event | Note |
|---|---|---|---|---|
| 18:19:06.750 | client-01 | L01 | file_change_anomaly | writes_observed=37 |
| 18:19:07.292 | client-01 | L02 | artifact_name_observed | .akira, akira_readme.txt |
| 18:19:07.855 | client-01 | L03 | file_open_failed | invoice-104.csv.akira |
| 18:19:08.415 | client-02 | L04 | backup_job_completed | RP-LIVE-A copy-completed |
| 18:19:09.012 | client-03 | L05 | sensor_heartbeat | coverage baseline |
| 18:19:09.550 | client-01 | L06 | encryption_impact_confirmed | T1486 |
| 18:19:10.122 | client-01 | L07 | host_isolated | containment |
| 18:19:10.659 | client-02 | L08 | scheduled_read | CRQ-LIVE-08 read-only |
| 18:19:11.283 | client-03 | L09 | network_service_discovery | T1046 |
| 18:19:11.844 | client-02 | L10 | share_session_open | S-LIVE-72 |
| 18:19:12.432 | client-02 | L11 | share_write_burst | write_ops=23 |
| 18:19:12.957 | client-02 | L12 | write_not_authorized | T1078 |
| 18:19:13.541 | client-03 | L13 | sensor_coverage_gap | partial |
| 18:19:14.111 | client-02 | L14 | restore_integrity_failed | RP-LIVE-A mismatch |
| 18:19:14.687 | client-02 | L15 | share_session_open | still-open |
| 18:19:15.285 | client-02 | L16 | restore_sample_verified | RP-LIVE-B sample-only |
| 18:19:15.838 | client-03 | L17 | asset_ip_binding_verified | .64 |
| 18:19:16.433 | client-01 | L18 | isolation_control_rechecked | outcome=isolated |