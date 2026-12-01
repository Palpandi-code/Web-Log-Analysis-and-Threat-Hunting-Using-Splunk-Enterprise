# Checking the HTTP 500 server errors

Next, I looked at the 194 `HTTP 500` responses to see whether they were spread across both web servers or isolated to one.

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| search status=500
| spath input=_raw path=host output=web_server
| stats count as server_errors by web_server
| sort - server_errors
```

![Server error counts](screenshots/13_http_500_server_analysis.png)

`thc-web02` had 158 errors compared to 36 on `thc-web01`. To make sure that wasn't just due to higher traffic on `web02`, I calculated the error rate relative to total requests per server:

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| spath input=_raw path=host output=web_server
| stats count as total_requests count(eval(status=500)) as server_errors by web_server
| eval error_rate=round(server_errors/total_requests*100,2)
| sort - error_rate
```

![Server error rate comparison](screenshots/14_server_error_rate_comparison.png)

| Server | Requests | HTTP 500 | Error rate |
| --- | ---: | ---: | ---: |
| `thc-web01` | 1,447 | 36 | 2.49% |
| `thc-web02` | 1,423 | 158 | 11.10% |

Both servers handled roughly the same traffic volume, so `thc-web02` genuinely had about 4.5x the error rate. I broke those `500` errors down by URI to pinpoint the failing endpoint:

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| search status=500
| spath input=_raw path=host output=web_server
| stats count as server_errors by web_server uri
| sort - server_errors
```

![Errors by endpoint](screenshots/15_checkout_error_investigation.png)

`/checkout` on `thc-web02` accounted for 122 errors (62.89% of all `500` responses in the entire dataset), while `thc-web01` only had 3. I ran one last query to compare `/checkout` failure rates across both servers:

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| spath input=_raw path=host output=web_server
| search uri="/checkout"
| stats count as total_requests
        count(eval(status=200)) as successful_requests
        count(eval(status=500)) as server_errors
        by web_server
| eval error_rate=round(server_errors/total_requests*100,2)
| sort - error_rate
```

![Checkout error rates](screenshots/16_checkout_failure_rate.png)

| Server | Checkout requests | HTTP 200 | HTTP 500 | Other | Error rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| `thc-web01` | 129 | 115 | 3 | 11 | 2.33% |
| `thc-web02` | 231 | 94 | 122 | 15 | 52.81% |
| Total | 360 | 209 | 125 | 26 | 34.72% |

Over half of `/checkout` requests hitting `thc-web02` failed with `500` errors. Also, `45.155.205.99` triggered zero `500` responses, so this looks like an application or backend problem on `web02` rather than fallout from the scanner.

---

[Back to project overview](README.md)
