```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. Each function or branch the diff adds or changes, the case I ran, and the result:

- `coverage`, the settled-risk exemption (`internal/raddleparser/check.go:176-193`).
  - Case: the record bullet "Risk two waits on `done-task`." is listed in `SettledRisks` and no part carries it.
    `exempt` returns true, so no `risk-uncarried` is raised. Correct.
  - Case: criteria rows. The exempt function always returns false, so criteria behave as before. Correct.
  - Case: a settled entry that is itself invalid, for example its task is open. It is still exempt here, but `settledRisks` reports `risk-settled-invalid`, so the proposal still fails. Correct.
- `settledRisks`, entry not a record bullet ("Risk nine"). It reports once and `continue`s, skipping the later checks on text the record does not hold. Correct.
- `settledRisks`, entry also carried by a part. It reports. The bullet is not reported twice, because `coverage` neither flags it as uncarried nor as unknown. Correct.
- `settledRisks`, `landed` nil or `[]`, including JSON `"landed": null`. It reports "lists no landed task", and the loops after it run on empty input. Correct.
- `settledRisks`, `landed: ["other-open"]` on a bullet that names only `done-task`. The not-named finding fires. Correct.
- `settledRisks`, `landed` holds a slug the bullet names and that slug is open on the board. The open-work loop fires once: `slices.Compact` on a sorted list dedups repeated spans. Correct.
- `settledRisks`, a bullet with no backtick spans and `landed: ["x"]`. `named` is nil, so it reports "does not name". Correct.
- `settledRisks`, a bullet whose backtick span is no slug and `landed` lists that span. Case: "`internal/foo` may break" with `landed: ["internal/foo"]`. It passes as landed, because a span not on the board counts as gone. This is the design choice the summary documents, but nothing checks that the span is a slug at all. See F1.
- `backtickSpanPattern` on "``x``" and on an unpaired backtick. Double backticks match the inner `x`. An unpaired backtick is no match, so `named` is empty and any `landed` entry is refused. Correct.
- `openWork`, slug equals `board.Entry` (the Sketch, since `raddlecontext.go` sets Entry = Sketch). It returns false. Correct.
- `openWork`, open note slug. Only task and project kinds count, so it returns false. This matches the spec. Correct.
- `openWork`, task with status `draft` or released and not done. `Open = !IsDoneStatus`, so it returns true and the entry is refused. Correct.
- `Proposal.SettledRisks` and `Parse`. `rejectUnknownKeys` takes `settled_risks`, `risk` and `landed` from the json tags, so a proposal using the key parses, and an unknown sub-key is refused. `omitempty` keeps older proposals unchanged. Correct.
- Filing path (`raddlefile.go:547-556`). Board entries are built the same way (`Open = !IsDoneStatus`). Nothing in filing reads `SettledRisks`, and parts' `OpenRisks` still splice through `requireBullets`, so a settled bullet no part carries cannot break filing. Correct.
- `TestCheck` rows, traced by hand against `validProposal` and `validBoard`. Each row produces exactly the listed findings. Correct.
  - `SettledRiskWhoseTaskIsOpen`: reopening `done-task` with label mod-a would also trip `board-unchecked`, but the row's `BoardChecked` append prevents that.
  - `SettledRiskThatIsNoRecordBullet`: part-b still carries the real bullet, so only `risk-settled-invalid` is raised.

Findings:

- F1
  - Severity: LOW
  - Class: design
  - Location: `internal/raddleparser/check.go:445-453` (`settledRisks`)
  - Summary: `landed` may list any backtick span the bullet holds, even one that is no board slug, such as a path or identifier. A risk that names no task at all then passes as settled, because a span absent from the board counts as a landed task gone from the board.
  - Evidence: `check.go:441-453` builds `named` from every span, and `check.go:459-466` makes `openWork` false for any slug not on the board. `BoardContext.ValidateSlug` (`check.go:93-94`, wired in `raddlecontext.go:86-91`) could refuse a `landed` entry that fails the board's slug rules.

Tool calls:
1. `boardengine.IsDoneStatus`, the `raddleBoardContext` builder and the proposal decode lines: to learn what `Open` means and whether `settled_risks` decodes. My context had only grep hits for these.
2. `Parse` and `rejectUnknownKeys` in `proposal.go`, and `raddleBoardEntries` in `raddlefile.go`: to confirm unknown-key handling and the filing path's board context. My context lacked these bodies.

I created no throwaway repositories.
