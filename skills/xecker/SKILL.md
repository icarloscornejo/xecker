---
name: xecker
description: Check the result of a ticket from a clean context. Collects the ticket text, its acceptance criteria and the committed diff, runs `xecker check` (Claude, Codex and Gemini in parallel, read-only, engines from Crosscheck's saved config), and drives at most 3 rounds of fix and re-check before escalating to a person. Invoke with /xecker when a ticket's code is committed and about to merge. Never run it on your own initiative.
---

# Xecker

`xecker` (this plugin's own CLI, on `PATH` while the plugin is enabled) checks a
committed change against the ticket's own criteria. The engines never saw how
the change was built, they only get the ticket, the criteria, the diff and the
output of one test run that the script itself makes. They are read-only.

## Steps

1. **Gather.** Ticket id and text (write the text to a file), the acceptance
   criteria (a file, one criterion per line, no bullets, nothing that is not a
   criterion), the base revision (default `main`), and the repo's test command.
   If the repo has a test command it MUST be passed: without it the result can
   never be better than exit 4. Also gather the ticket's declared scope as a
   file of globs (`--scope`, the test and CI configuration the ticket may
   touch; none means none), the coverage command if the repo reports coverage
   (`--coverage-cmd`, prints one number) and the command that runs the BDD
   acceptance scenarios (`--bdd-cmd`). Never take these from the branch.
2. **Clean tree.** Everything is committed, nothing untracked or ignored (a
   `.doer/` folder is fine). The check refuses anything else with exit 64.
3. **Run**, round 1:
   `xecker check --ticket-id ID --ticket FILE --criteria FILE --base main --test-cmd 'CMD' --round 1`
4. **Act on the exit code:**
   - `0` pass: report it and the run id; merge is allowed.
   - `1` blocked: fix each blocking finding at its `file:line`, **commit the
     fix** (the tree must be clean), re-run with `--round` + 1. A
     `weakened_test [xecker]` finding (protected tests: a deleted, skipped or
     loosened test, config outside the scope, lower coverage) is fixed by
     restoring the test, never by changing the scope or the check.
     A `needs_split [xecker]` finding (the change is over 400 counted lines or
     15 files) is fixed by splitting the change into smaller ones. Never pass
     `--size-ok-by` yourself: an override is a named person's decision, given to
     you by that person with a reason.
   - `2` escalated (round 3 still blocked): stop. Tell the person the findings
     and the reason `still blocking after 3 rounds`. Do not run a 4th round.
   - `3` no engine ran, `4` unverified (tests not run, an engine failed, a
     criterion nobody could verify): not a pass. Say why and hand it to a
     person. Never treat them as approval.
   - `5` needs a person: the risk gate matched a path the policy on `main`
     reserves for a person and the policy is in enforce mode. Stop, name the
     paths it printed, do not advance the round. In observe mode (the default)
     the gate only prints what it would block and the check carries on.
   - `64`, `65`, `66`: setup or input problem. Report it, never advance the
     round counter, never count it as a pass.
5. **Mark alarms later.** `xecker mark RUN N real|false` once a finding is
   confirmed or dismissed; `xecker revert RUN` when a merged, approved diff is
   reverted; `xecker stats` prints the totals.

## Notes

- Engines and models come from Crosscheck's config (`/crosscheck-setup`);
  Xecker never writes it. `xecker --config get` shows what it resolved.
- A missing engine is skipped and said so; a failed one forces exit 4.
- Risk gate: `xecker gate` classifies the diff (pass or needs-human, with the
  matched paths) from the policy on local `main` (`.xecker/policy.json`, built-in
  defaults when absent); `xecker gate-report` says which path classes met their
  exit criterion. `check` runs the gate first. Never edit `.xecker/` to get past it.
- Metrics go to `~/.claude/xecker/metrics.jsonl` (or `$XECKER_STATE_DIR`).
