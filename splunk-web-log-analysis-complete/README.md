# Web Log Analysis & Threat Hunting with Splunk

`Splunk Enterprise` · `SPL` · `SOC Analyst Lab`

## About this project

I built this lab to practise investigating web server logs in Splunk the way a SOC analyst would—starting from raw log validation, establishing a baseline, and separating potential security activity from regular application errors.

Looking through the logs, three issues stood out: heavy duplicate indexing, one client showing signs of automated scanning, and a broken `/checkout` endpoint on one of the web servers.

| Finding | Summary |
| --- | --- |
| Duplicate records | 80% of indexed events were extra copies |
| Suspicious client (`45.155.205.99`) | 150 requests total, 96% returning HTTP 404 |
| Checkout issue (`thc-web02`) | 52.81% HTTP 500 error rate on `/checkout` |

## Investigation walkthrough

- [About this project](01-introduction.md)
- [Lab setup](02-lab-setup.md)
- [Checking log ingestion](03-log-ingestion-validation.md)
- [Deduplicating the search baseline](04-duplicate-event-analysis.md)
- [HTTP status baseline](05-http-status-baseline.md)
- [Investigating suspicious traffic](06-suspicious-traffic-analysis.md)
- [Checking the HTTP 500 server errors](07-server-error-analysis.md)
- [MITRE ATT&CK mapping](08-mitre-attack-mapping.md)
- [Next steps & triage recommendations](09-triage-recommendations.md)
- [Scope & limitations](10-scope-and-limitations.md)
- [Key takeaways](11-key-takeaways.md)
- [References](12-references.md)

## Lab setup

| Detail | Value |
| --- | --- |
| Tool | Splunk Enterprise |
| Index | `tch-web` |
| Log file | `thc_web.ndjson` |
| Sourcetype used | `_json` |
| Web servers | `thc-web01`, `thc-web02` |
| Time range | All time |

*(Note: This was an offline lab using saved web logs, not a live production incident.)*

## Skills demonstrated

- Splunk SPL and web log analysis
- Log ingestion validation and deduplication
- HTTP traffic baselining and security triage
- MITRE ATT&CK mapping and investigation reporting
