---
round: 1
focus:
  - "D5 and Open risks: NuGet fallback folders and `NUGET_FALLBACK_PACKAGES` are said to be read from documentation and untried in a tent. Settle whether this is a deferred research question the design rests on (rubric: deferred research question), or a pinned tool fact; likewise the rustup/`CARGO_HOME` line and the `~/.nuget/NuGet/NuGet.Config` private-feed line."
  - "D6 and D2: the tool facts that PATH link resolution turns fnm's `/run/user/<uid>/fnm_multishells/<id>/bin` into the Node install's `bin`, and that tenter gives a nested start its own TMPDIR, are stated without an observed result or pin (unpinned tool fact). Check each carries its evidence."
  - "D4, D5, D6, D10, D13: each adds a refusal, probe, escape or removed guard (link/outside-path refusal, npmrc probe, `required: true`, host-path-only-when-exists, old-copy refusal). Check each states what it can skip or let through and what bounds it (attack-surface question)."
  - "Acceptance criteria: D2, D4, D5, D6, D10, D13 ask for tests. Check against the test-economy rule that they are table rows or single tests where admitted rather than a test per case, and that each names intent and tier. Also check whether D11's size and D10's `required` have a named check, and whether Review-only criteria (D3, D7, D8, D11) leave a measurable check unnamed."
  - "Decision-vs-run-limit: D1, D9, D13 and the follow-up note in Open risks. Check no Decision asks the run to change a board entry, file or promote a task, write a hub-wide config, or write `_tenter/` or approve a policy; check the Q12/Q13 questions are correctly routed as parent questions versus choices the writer can make."
  - "Completeness before leanness: Decisions D1 and D2 rest on tenter's task `nested-start-private-tmp-dir` and an unreleased tenter version. Check that what the plan writer needs (required tenter version, what the fixture must hold) lives in decision-record.md, not only in support-log.md, and that nothing in support-log.md's Interview carries a requirement missing from the record."
  - "Consistency: Scope In/Out against D1-D13 (for example the Codex template, `docs/` files, the bump, Out's pointers to D1/D2/D9/D13), the Constraints cited facts against the Decisions that depend on them, and the Q12/Q13 ledger entries against Open risks."
---

Seed focus for round 1. Entries name where to look and the question to settle; no verdicts. Excluded by the rubric's Do-not-flag list: missing plan-writer notes, missing rejected alternatives in the record, call-site enumeration, and single-case tests.
