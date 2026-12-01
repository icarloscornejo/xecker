# Xecker

**Doer does. Xecker checks.**

Xecker is pronounced **"checker"**. It is the companion to [Doer](https://github.com/icarloscornejo/doer): Doer takes a ticket to merge-ready code, and Xecker checks that result before it merges, from a clean context, against the ticket's own criteria.

## Why the X

The X reads as "ch". It is a nod to El Salvador, where the author is from: in Nahuat, the native language of the country, the letter x carries a soft "sh" sound that sits right next to "ch" (xuchit, "flower"), and it still shows in place names like Texistepeque. Here it is read all the way to "ch": Do-er and Xeck-er, one does, the other checks.

## Status

Work in progress. The first tickets:

1. Check the result, not the plan: a clean-context reviewer gets the ticket, its acceptance criteria and the diff, runs the tests or the app, and blocks with file and line. At most three rounds, then it escalates to a person. Engines are configurable like [Crosscheck](https://github.com/icarloscornejo/plan-mode-crosscheck) (Claude, Codex, Gemini).
2. Risk gate: a policy file per repo, read from main, lists the paths that still need a person (CI and workflows, agent rules, auth, payments, migrations, infra, secrets). A classifier, not the agent that wrote the change, decides. It starts in observe mode, and every human path carries a measurable criterion to become automatic.
3. Protected tests: diffs that delete or weaken tests, lower coverage or touch CI outside their scope are refused.
4. Size limit: changes over 400 lines of non-test code or 15 files are split, not merged.

Xecker keeps its own metrics: diffs checked and passed on the first round, rounds, findings by type (weakened tests, bugs, unmet criteria), real versus false alarms, escalations and why, cost and time per check and per engine, and reverts after merge of diffs it approved.

## Use

```
xecker check --ticket-id ID --ticket ticket.md --criteria criteria.md \
  --base main --test-cmd 'make test' --round 1
```

Exit codes: 0 pass, 1 blocked (file and line printed), 2 escalated to a person
after round 3, 3 no engine ran, 4 unverified (never a pass), 5 needs a person
(risk gate, enforce mode), 64 bad input, 65 bad config, 66 no `timeout` or
`gtimeout`. In Claude Code, `/xecker` drives the rounds. `xecker mark RUN N
real|false`, `xecker revert RUN` and `xecker stats` feed and read the metrics
file. Engines and models come from Crosscheck's saved config; run
`/crosscheck-setup` first. Test it with `bash tests/selftest.sh`.

### Risk gate

`xecker gate [--base REV] [--head REV]` prints `gate: pass` or one
`gate: needs-human <class>: <paths>` line per matched class. `check` runs it
first. The classifier looks at paths only (both sides of a rename), from the
policy file `.xecker/policy.json` **on the local `main` branch**: never from
`--base`, never from the branch under review, so the agent that wrote the change
cannot loosen it. Without the file, defaults apply: CI and workflows, agent rules
(`.claude/`, `CLAUDE.md`, `AGENTS.md`), auth, payments, migrations, infra,
secrets. A change to `.xecker/` is always for a person.

```json
{"mode": "observe",
 "paths": [{"id": "ci", "globs": [".github/workflows/*"], "exit": {"merges": 20}}]}
```

- Globs match at any depth and ignore case; a trailing `/` means the directory.
  A file with a `paths` list replaces the default classes.
- `mode` is `observe` (default: prints and records what it would block, never
  blocks) or `enforce` (exit 5, before any test or engine runs).
- `exit.merges` is the exit criterion: N merges (one per ticket id, counted from
  passing checks) without a revert in that class. `xecker gate-report` prints
  per class the clean count, the need and whether it is met, plus how many diffs
  it would have blocked. Releasing a class is a person editing the policy on main.
- An invalid policy, no local `main`, or any git failure stops with 64 or 65. It
  never reads as a pass.

### Protected tests

`check` refuses a diff that deletes or weakens the tests guarding it, before the
test run and before any engine, and prints `file:line weakened_test [xecker]
rule: summary` for each one:

| Rule | Refused when |
|---|---|
| `deleted-test-file` | a test file is deleted, or renamed to a new extension or out of the test names |
| `deleted-test` | more test declarations are removed than added (per language) |
| `skipped-test` | a skip marker is added (`skip`, `only`, `xfail`, `@Ignore`, `@Disabled`, bats `skip`, `@skip` tags) |
| `removed-assertion` | more assertions are removed than added (per language; `Then` lines in `.feature` files count) |
| `loosened-assertion` | a hunk that removes an assertion adds a known always-true one |
| `config-outside-scope` | test or CI configuration changes outside `--scope FILE` |
| `coverage` | `--coverage-cmd` prints a lower number on the change than on the base |

`--scope FILE` is the ticket's declared scope (one glob per line, relative to
the repo root, from whoever runs the check, never from the branch); with none,
no test or CI configuration change is allowed. `--bdd-cmd CMD` runs the BDD
acceptance scenarios in the script, outside the agent under review. A repo that
does not report coverage passes no `--coverage-cmd` and the output says so.

Limits: the rules are textual and conservative, so a test removed on purpose is
refused and a person decides. Counts are per language over the whole diff, so
an unrelated new test offsets one removal, and an edited `Then` line nets to
zero. Config files are a fixed list (CI files, `jest.config.*`, `pytest.ini`,
`conftest.py`, `tox.ini`, `setup.cfg`, `.coveragerc`, `jacoco*` and a few more),
not `package.json` or build files. A path git still quotes is read as a test
file. The coverage base is a copy without `.git`. Coverage and BDD are
command-driven, so they hold for any language.

### Size limit

`xecker size [--base REV] [--head REV]` and `check` count the change: lines
added plus deleted, in files that are not lockfiles, tests, fixtures, docs or
declared in the policy. Over **400 lines** or **15 files** it is `needs-split`:
`check` prints `(no location) needs_split [xecker] needs-split: 401 lines (limit
400), 6 files (limit 15)` and exits 1 (2 at round 3), `size` exits 1. A change
that size is split, not merged.

- The project's own version line (`"version": "1.2.3",`) is not counted, so a
  bump cannot tip a change over. Other pins count.
- Declare where tests and frozen data live in `.xecker/policy.json` on main:
  `{"size": {"test_paths": ["src/*.spec.*"], "data_paths": ["manifests/*.json"],
  "embedded_tests": [{"globs": ["lib/tool.sh"], "from": "^# ---- tests"}]}}`.
  In a file under `embedded_tests`, every line from the first match of `from` to
  the end counts as test code. Without a declaration, a code file that holds test
  declarations is counted whole and the output says the tests could not be
  separated.
- Override, for a person who owns the call: `check --size-ok-by "Ana Perez"
  --size-reason "generated data, reviewed by hand"`. Both are required and go
  to the metrics log (`xecker stats` counts them in `size_overrides`). The name is
  self-reported.

## Known limits

- Engines only read. The script runs the tests once and gives them the
  evidence; a criterion that needs the running app is reported as unverified
  (exit 4), not passed.
- Run it in a dedicated checkout: the tree must be clean, ignored files
  included, and nothing may change during the run.
- Claude and Gemini run in the repo, so they can load its agent rules. Codex runs
  in a temp directory with copies of the ticket material only.
- Exit 0 stops a merge only if whoever calls the script enforces it.
- The gate trusts the local `main` ref (a stale or moved `main` changes the
  policy and the range), and ticket ids and `metrics.jsonl` are self-reported,
  so the exit-criterion count informs a person, it never releases a class alone.
  A repo whose trunk is not `main` is not supported by the gate yet.

## License

MIT
