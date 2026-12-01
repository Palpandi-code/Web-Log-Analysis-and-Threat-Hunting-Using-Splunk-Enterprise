# Scope & limitations

Because this investigation only used HTTP access logs:
- I couldn't see response bodies, so I can't confirm whether the six `HTTP 200` responses to `45.155.205.99` exposed sensitive data.
- I didn't have authentication logs, WAF telemetry, or backend application traces to verify user impact on `/checkout` or confirm the scanner's intent.
- Using `dedup _raw` works here because the dataset has no sub-second unique event IDs and the duplicates came from re-indexing the same file, though in production I'd fix the ingestion pipeline rather than rely on search-time deduplication.

---

[Back to project overview](README.md)
