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

## License

MIT
