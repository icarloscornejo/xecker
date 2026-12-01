# Changelog

All notable changes to Xecker. Follows SemVer.

## 0.4.0

Size limit: a change over 400 lines of non-test code or over 15 files is split, not merged.

- **`xecker size [--base REV] [--head REV]`** prints `size: N lines (limit 400), M files (limit 15)`
  and exits 0, or 1 with `size: needs-split`. It writes no metrics.
- **In `xecker check`**, right after protected tests and before the criteria, the
  tests and any engine. Over a limit is a `needs_split` finding from `xecker`
  with no file or line (`needs-split: 401 lines (limit 400), 6 files (limit 15)`),
  exit 1 (2 at round 3), in the same metrics file with its own finding id, so
  `xecker mark` works. Every check also writes a `size` event (lines, files,
  pins, files whose tests could not be separated, over, override).
- **What counts**: lines added plus lines deleted in changed files. Never counted,
  in lines or in files: lockfiles, tests, fixtures, docs (`*.md`, `*.txt`,
  `docs/`, `LICENSE`, `CHANGELOG`) and what the policy on main declares. The range
  starts at the oldest common ancestor of main, `--base` and HEAD, so `--base`
  cannot shrink it. A rename counts as delete plus add. A binary file is one file
  and no lines, decided from its bytes (not from `.gitattributes`) and not by the
  branch: binary on both sides, or a new file with an asset extension (`.png`,
  `.jar`, `.bin`, ...). A NUL byte put into a code file does not hide its lines.
  `docs/`, `fixtures/`, `testdata/` and `__snapshots__/` excuse only non-code files:
  a script under `doc/` counts.
- **Version-pin lines are not counted**: a changed line whose key is exactly
  `version`, `VERSION` or `__version__` (optionally quoted) with a dotted number
  as value, so a 2-line bump cannot turn 399 into 401. The output says how many
  were left out (`version-pin lines not counted: 2`). Other pins (`NODE_VERSION=`,
  `kotlinVersion = `, dependency versions) are code and count. A file that only
  changes pins, tests or declared paths is not counted as a file either. Limit: a
  Cargo `version = "1.0"` under a dependency table reads as a pin.
- **`size` in `.xecker/policy.json` on main** (a policy with only `size` keeps
  the default risk classes): `test_paths` and `data_paths` (globs, for example
  frozen JSON manifests) and `embedded_tests`: `[{"globs": [...], "from": "<ERE>"}]`,
  where every line from the first match of `from` to the end of the file is test
  code. Limits: that region is trusted to be tests, so code appended below an
  unchanged marker is not counted; a marker the branch wrote itself, and any new
  file in a declared glob, count whole.
- **Without a declaration** a code file that holds test declarations (`@test`,
  `def test_`, `@Test`, `it(`, `describe(`, `#[cfg(test)]`, ...) is counted whole
  and listed: `size: tests inside code files could not be separated: a, b`.
- **Override**: `check --size-ok-by NAME --size-reason TEXT`, both required (a
  generic name such as `claude` or `bot`, or a reason under 10 characters, is exit
  64, before anything is written). An accepted override goes to the `size` event
  and `xecker stats` shows `size_overrides`. The name is self-reported.
- `.paths` is optional in the policy file.

## 0.3.0

Protected tests: a change cannot pass by deleting or weakening the tests that guard it.

- **Deterministic step in `xecker check`**, right after the risk gate and before
  the criteria, the test run and any engine. A refusal is a `weakened_test`
  finding from `xecker` (`file:line weakened_test [xecker] rule: ...`), exit 1
  (2 at round 3), recorded in the same metrics file with its own finding ids, so
  `xecker mark` works on it. No test command and no engine runs for it.
- **Rules**: `deleted-test-file`, `deleted-test`, `skipped-test` (skip, only,
  xfail, `@Ignore`, `@Disabled`, bats `skip`, feature tags), `removed-assertion`,
  `loosened-assertion`, `config-outside-scope` and `coverage`. A test file
  renamed out of the tests (new extension or outside the test names) counts as
  deleted. Per language: shell and bats, TypeScript and JavaScript, Kotlin and
  Java, Python, Go and `.feature` files.
- **`--scope FILE`**: the ticket's declared scope, one glob per line, from the
  harness and never from the branch. Test and CI configuration outside it is
  refused; with no scope nothing is allowed.
- **`--coverage-cmd CMD`**: prints one number. It runs on the change and on the
  oldest common ancestor of main, `--base` and HEAD; a lower number refuses. A
  repo that does not pass it is told `coverage: not reported by this repo`.
- **`--bdd-cmd CMD`**: acceptance criteria written as BDD run in the script,
  outside the engines; a failing run blocks as `unmet_criterion`.
- The scan reads the diff from the oldest common ancestor of main, `--base` and
  HEAD, so `--base` cannot hide a deletion.

## 0.2.0

Risk gate: paths that still need a person.

- **Policy file** `.xecker/policy.json`, read from the local `main` only (never
  from `--base` or the branch under review), with built-in defaults for CI and
  workflows, agent rules, auth, payments, migrations, infra and secrets. A
  change to `.xecker/` is itself needs-human.
- **`xecker gate`** classifies a diff as pass or needs-human with the matched
  paths, from paths only and fail closed (a git failure is 64, never a pass).
  `check` runs it first, before the criteria and the tests.
- **Observe mode by default**: it records what it would block in the metrics and
  never blocks. `"mode": "enforce"` on main makes it exit 5.
- **`xecker gate-report`** prints per class the merges without a revert, the
  exit criterion and whether it is met.
- **Selftest** covers policy tampering from the branch, renames, an empty diff,
  invalid policies and the exit criteria.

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
