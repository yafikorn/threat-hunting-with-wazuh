# Steps

1. SSH to three VMs, pulled journal:
   `journalctl --utc -t th-rw-live --grep "run=<run-id>"`
2. Recorded UTC timestamps and event IDs (L01–L18).
3. OSINT: searched `.akira` and `akira_readme.txt` on CISA/FBI.
   Found AA24-109A (updated 2025-11-13).
4. Wazuh Discover: base filter dataset + run ID, then Q1–Q7.
5. Mapped L06/T1486, L12/T1078, L09/T1046.
6. Wrote NO-GO decision with re-evaluation criteria.