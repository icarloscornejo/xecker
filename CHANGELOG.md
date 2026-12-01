# Changelog

All notable changes to Xecker. Follows SemVer.

## 0.1.0

First check: the result of a ticket, judged from a clean context.

- **`/xecker` and `xecker check`.** Input is the ticket text, its acceptance
  criteria (numbered AC-1.. by the script) and the committed diff against a
  base revision (default `main`). The tree must be clean, so the diff, the tests
  and the engines all describe one revision.
- **Engines.** Claude, Codex and Gemini in parallel, read from Crosscheck's saved
  config (never written). Missing engine: skipped and said. Same read-only flags
  as Crosscheck; Gemini carries Crosscheck's read check; Codex runs in a temp
  directory holding only copies of the ticket material, so the candidate's own
  `AGENTS.md` is not loaded.
- **Tests.** The script runs the repo's test command once and gives the engines
  the evidence, because a read-only engine cannot run it. No test command means
  the result can never pass (exit 4).
- **Findings** typed `bug`, `unmet_criterion`, `weakened_test` or `other`, with
  file and line. An engine that failed, was denied tools, or gave an invalid
  answer never counts as a review.
- **Exit codes.** 0 pass, 1 blocked, 2 escalated at round 3, 3 no engine ran,
  4 unverified, 64 bad input, 65 bad config, 66 no `timeout`/`gtimeout`.
- **Metrics** in `metrics.jsonl`: runs, rounds, findings by type, marks
  (`xecker mark`), reverts of approved runs (`xecker revert`), cost and time per
  engine, escalations by reason (`xecker stats`).
- **Selftest.** `bash tests/selftest.sh`: engines are stubs replaying recorded
  outputs on a PATH built per case, so no model is ever called.
