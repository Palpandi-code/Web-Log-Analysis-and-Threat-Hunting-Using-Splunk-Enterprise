# Investigating suspicious traffic

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| search status=404
| stats count as failed_requests by client_ip
| sort - failed_requests
| head 10
```

![Clients with the most 404 responses](screenshots/07_top_404_clients.png)

One IP—`45.155.205.99`—caused 144 out of the 310 `404` errors (46.45%). The next highest client only had 7.

I pulled all activity from `45.155.205.99` to see its full breakdown:

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| search client_ip="45.155.205.99"
| stats count as total_requests by status
| sort - total_requests
```

![Client response codes](screenshots/08_client_status_analysis.png)

| Total requests | HTTP 404 | HTTP 200 |
| ---: | ---: | ---: |
| 150 | 144 (96%) | 6 (4%) |

A high `404` rate alone isn't enough to call something an attack, so I checked which URIs the client was hitting and how those requests behaved.

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| search client_ip="45.155.205.99"
| stats count as requests by uri status
| sort - requests
```

![Requested resources and response codes](screenshots/09_client_uri_analysis.png)

It requested seven distinct URIs, including admin and configuration paths. Since six requests actually returned `200 OK`, I inspected those events directly.

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| search client_ip="45.155.205.99" status=200
| table timestamp client_ip method uri status host user_agent
```

![HTTP 200 events](screenshots/10_http_200_analysis.png)

The default `host` field only showed `splunk` (the forwarder/indexer host), so I used `spath` to pull the actual web server name out of the raw JSON payload.

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| search client_ip="45.155.205.99" status=200
| spath input=_raw path=host output=web_server
| table timestamp client_ip method uri status web_server user_agent
| sort timestamp
```

![Actual web server extracted from JSON](screenshots/11_web_server_extraction.png)

All six `200` responses came from `thc-web01` on 21 November 2026 between 02:00:00 and 02:08:20 UTC—each `GET` request spaced exactly 100 seconds apart.

Finally, I checked the `user_agent` string across all 150 requests from this IP:

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| search client_ip="45.155.205.99"
| stats count as requests by user_agent
| sort - requests
```

![User-agent results](screenshots/12_user_agent_analysis.png)

Every single request used `python-requests/2.32`. Between the scripted user agent, the 96% `404` rate on sensitive paths, and the fixed 100-second interval on the `200` responses, this looks like automated reconnaissance. Even though a `200` status doesn't confirm data exposure—and user agents are trivial to spoof—this IP is worth escalating for further review.

---

[Back to project overview](README.md)
