# Next steps & triage recommendations

If this were a live environment, here is how I would route each issue:

| Finding | Suggested priority | Owner | Action |
| --- | --- | --- | --- |
| Duplicate log ingestion | Medium | SIEM engineering | Check `inputs.conf` on the forwarder, fix the `tch -web` sourcetype typo, and stop duplicate ingestion without altering raw evidence. |
| Suspected scanning (`45.155.205.99`) | High | Tier 2 SOC | Verify whether the IP belongs to an authorized scanner, check WAF/auth logs, and confirm with the app team that the six `200` responses didn't expose sensitive content. |
| `/checkout` errors on `thc-web02` | High | Application support | Check application stack traces, recent deployments on `web02`, and database/payment gateway connectivity, then monitor error rates after patching. |

---

[Back to project overview](README.md)
