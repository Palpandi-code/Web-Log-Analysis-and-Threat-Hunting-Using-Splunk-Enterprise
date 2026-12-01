# About this project

I built this lab to practise investigating web server logs in Splunk the way a SOC analyst would—starting from raw log validation, establishing a baseline, and separating potential security activity from regular application errors.

Looking through the logs, three issues stood out: heavy duplicate indexing, one client showing signs of automated scanning, and a broken `/checkout` endpoint on one of the web servers.

| Finding | Summary |
| --- | --- |
| Duplicate records | 80% of indexed events were extra copies |
| Suspicious client (`45.155.205.99`) | 150 requests total, 96% returning HTTP 404 |
| Checkout issue (`thc-web02`) | 52.81% HTTP 500 error rate on `/checkout` |

---

[Back to project overview](README.md)
