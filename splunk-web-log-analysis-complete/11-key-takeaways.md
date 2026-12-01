# Key takeaways

- **Validate ingestion first:** Checking `dc(_raw)` early caught 80% duplicate data that would have thrown off every metric in the lab.
- **Rates matter more than raw counts:** Comparing `HTTP 500` percentages per server made `thc-web02`'s `/checkout` failure obvious.
- **Separate security alerts from ops bugs:** Not every spike in errors is an attack—correlating client IPs against status codes helped isolate the automated scanner from the broken checkout service.

---

[Back to project overview](README.md)
