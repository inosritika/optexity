# Learning-memory assignment artifacts

This folder makes the assignment deliverables directly reviewable in the PR:

```text
test_automation.json
  -> Browser Use raw history
  -> browser_use_action_cache.json
  -> validated cache-to-Automation conversion
  -> test_automation_cached.json
  -> draft replay
  -> active-memory replay
```

## Artifact map

### `roboform/` — original assignment case

- `test_automation.json`: starting Browser Use agentic Automation.
- `browser_use_action_cache.json`: exact compiler output from the successful run.
- `test_automation_cached.json`: exact cache-derived deterministic Automation.
- `raw_history_manifest.json`: hash and provenance for the sensitive raw history.

This is the original assignment proof. Its cached Automation was constructed
from compiler evidence before automatic conversion was added.

### `books_to_scrape/` — difficult multi-page automatic-conversion case

- `test_automation.json`: exact starting agentic Automation.
- `browser_use_action_cache.json`: exact cache generated from discovery.
- `automation_conversion_plan.json`: ordered conversion decisions.
- `automation_conversion_report.json`: complete conversion audit record.
- `test_automation_cached.json`: exact automatically generated Automation.
- `raw_history_manifest.json`: hash and provenance for the sensitive raw history.

The task uses visible UI navigation only: home -> Mystery -> page 2 -> product,
then verifies the title, breadcrumb, price, and stock across four URLs.

## Results

See [`results/RESULTS.md`](results/RESULTS.md) for reviewer-friendly tables and
[`results/results.csv`](results/results.csv) for machine-readable values.

Important metric boundary: cache conversion and deterministic replay actions
used zero LLM calls. Replay token totals are from one final semantic judge.

## Raw-history policy

Full raw histories are intentionally not committed because they contain model
reasoning and complete DOM/browser state. The committed manifests identify the
exact local source artifact using SHA-256 and byte size without publishing that
sensitive runtime trace.
