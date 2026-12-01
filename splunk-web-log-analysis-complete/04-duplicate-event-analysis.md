# Deduplicating the search baseline

Next, I used `dc(_raw)` to compare total indexed events against distinct raw records—first inside `_json`, then across the whole index.

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| stats count as total_events
        dc(_raw) as unique_raw_events
| eval duplicate_events=total_events-unique_raw_events
```

![Duplicates within JSON](screenshots/03_json_duplicates.png)

```spl
index="tch-web" source="thc_web.ndjson"
| stats count as total_events
        dc(_raw) as unique_events
| eval duplicate_events=total_events-unique_events
| eval duplicate_percentage=round((duplicate_events/total_events)*100,2)
```

![Overall duplicate count](screenshots/04_overall_duplicates.png)

| Scope | Total | Distinct | Extra copies |
| --- | ---: | ---: | ---: |
| `_json` | 8,610 | 2,870 | 5,740 |
| All sourcetypes | 14,350 | 2,870 | 11,480 |

80% of the indexed events were duplicates. To keep the rest of my counts accurate, I filtered to `sourcetype="_json"` and added `dedup _raw` to every search.

```spl
index="tch-web" source="thc_web.ndjson" sourcetype="_json"
| dedup _raw
| stats count as clean_events
```

![Deduplicated baseline](screenshots/05_clean_baseline.png)

That brought the dataset down to the expected 2,870 unique events. (`dedup` only cleans the search results—it doesn't fix the underlying input config or delete stored duplicates.)

---

[Back to project overview](README.md)
