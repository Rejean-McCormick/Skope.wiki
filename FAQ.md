# Frequently asked questions

### Does the ZIP install a complete Wikidata database?

No. It contains code, configuration, fixtures and tests, but not the large finished SQLite index, full dump or access sidecars.

### Is Skope fully offline?

Core discovery and analysis use local files. The program's batch identity ranking does **not** fetch documentary web pages. The term “offline-first” does not imply that source files appear automatically or that external sources were verified.

### Does `Calculate scope` collect all matching QIDs?

No. It produces a bounded preview (at most 10,000 nodes). Collection requires an explicit, separate disk-backed job.

### Can I use `direction: both` for QID collection?

No. The preview validator permits `both`, but the batch collector requires a single direction and explicit property filter.

### Does `max_entities: 0` remove all limits?

It removes the **requested mass-job QID cap**, not the HTTP preview limit. A large export becomes a **plan ZIP**, not a complete inventory.

### Does a Canada-prioritized scope include only Canadian taxa?

No. Mass collection does not filter by geography; even preview geography is derived from incomplete, bounded indexed signals.

### Can Skope automatically build the random-access index if it is missing?

No. Full extraction fails preflight if required existing source access components are absent.

### Are recognized Catho names necessarily the right Wikidata identities?

No. Recognition source context does not establish a particular QID identity. Human review and corroborating documentary material remain essential.

### Does an identity score of 90 mean 90% certainty?

No. It is a weighted heuristic number with no calibrated probability interpretation.

### Does confirming a batch update Kristal or download new works?

No. It writes Skope-local decisions and audit entries only. Further acquisition/import is separate and explicit.

### Is a full Wikidata record guaranteed accurate?

No. It preserves what the referenced Wikidata dump contains, including its claims and references, but those may be missing or incorrect.

### Does the official source verification run over the 96 GiB dump every time?

No. Preflight checks an existing verified manifest and metadata rather than rehashing the entire dump on every extraction.

### Can I expose Skope as a public service?

Not as configured. The service enforces loopback access and has no intended public-user authentication boundary.

### Which release is this wiki for?

Source/backend release **0.14.4**; some distribution metadata and older README headings still mention earlier versions. See [Known Limitations](Known-Limitations).
