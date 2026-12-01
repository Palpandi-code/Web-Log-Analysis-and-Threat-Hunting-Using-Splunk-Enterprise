# Tools and Resources

This investigation was carried out using Splunk Enterprise, a structured web log dataset, and security reference materials to support the analysis and interpretation of findings.

**Splunk Enterprise:** The primary SIEM platform used to explore web server logs, establish traffic baselines, investigate anomalies, and identify potential security threats.

**Search Processing Language (SPL):** Used for filtering, aggregating, correlating, and analyzing log events to extract meaningful security insights.

**Web Server Logs (`thc_web.ndjson`):** The source dataset containing client IP addresses, HTTP methods, response codes, requested resources, timestamps, and user-agent information.

**MITRE ATT&CK:** A cybersecurity framework referenced to classify suspected reconnaissance activity under the Active Scanning technique (T1595).

## Investigation Environment

- **Index:** `tch-web`
- **Sourcetype:** `_json`
- **Web Servers:** `thc-web01` and `thc-web02`
- **Search Time Range:** All time
- **Environment:** Offline SOC investigation lab

The analysis was performed on previously collected web server logs to simulate a practical SOC investigation without interacting with a live production environment.

---

[Back to project overview](README.md)
