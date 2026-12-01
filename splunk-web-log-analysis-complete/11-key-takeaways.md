# Key takeaways

- **Validate ingestion first:** Checking `dc(_raw)` early caught 80% duplicate data that would have thrown off every metric in the lab.
- **Rates matter more than raw counts:** Comparing `HTTP 500` percentages per server made `thc-web02`'s `/checkout` failure obvious.
- **Understand HTTP response codes:**  Analyzing HTTP status codes helped me understand normal web traffic, identify suspicious requests, and recognize server-side errors.

---

[Back to project overview](README.md)
