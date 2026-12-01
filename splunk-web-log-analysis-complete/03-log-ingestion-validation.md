# Checking log ingestion

Before hunting for anomalies, I checked if the dataset was indexed cleanly. Splunk showed 14,350 events, even though the source file was supposed to contain 2,870 records.

```spl
index="tch-web"
| stats count by sourcetype
| sort - count
```

![Event counts by sourcetype](screenshots/01_sourcetype_counts.png)

Two of the sourcetype names looked nearly identical. I wrapped them in brackets and checked their string lengths to see what was different:

```spl
index="tch-web"
| eval visible_sourcetype="[" . sourcetype . "]"
| eval sourcetype_length=len(sourcetype)
| stats count by visible_sourcetype sourcetype_length source
| sort - count
```

![Checking sourcetype names](screenshots/02_sourcetype_validation.png)

| Sourcetype | Events |
| --- | ---: |
| `_json`    | 8,610      |
| `tch -web` | 2,870      |
| `tch-web`  | 2,870      |

One sourcetype had a additional space in its name, and all three came from `thc_web.ndjson`—meaning the file had been ingested multiple times.

---

[Back to project overview](README.md)
