# HTTP status baseline

With clean numbers, I broke down the traffic by HTTP status code to see what normal looked like in this dataset.

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| fillnull value="Missing" status
| stats count as total_requests by status
| eventstats sum(total_requests) as total
| eval percentage=round((total_requests/total)*100,2)
| table status total_requests percentage
| sort - total_requests
```

![HTTP status distribution](screenshots/06_http_status_baseline.png)

| Status | Meaning | Requests | Percentage |
| --- | --- | ---: | ---: |
| 200 | OK | 2,238 | 77.98% |
| 404 | Not found | 310 | 10.80% |
| 500 | Internal server error | 194 | 6.76% |
| 301 | Permanent redirect | 128 | 4.46% |

Most traffic returned `200 OK`, so I started by checking who was generating the `301` `404` responses.

---

[Back to project overview](README.md)
