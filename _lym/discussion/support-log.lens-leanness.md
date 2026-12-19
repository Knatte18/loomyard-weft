```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, looking for what to move or cut.

- **LOW** — `## Auto-mode assumptions`: all four bullets restate choices already made in D1, D3 and D10, and in the ledger's Q1, Q2, Q3 and Q5.
  - Evidence: "A separate core package over in-package pure functions…" repeats D1. "`fakeGit` and the `planindex` fakes go entirely…" repeats D3.
  - Fix: keep only what no decision states. That is the bet that real-git flows will not blow the time budget. Otherwise cut each bullet to a reference such as "the D1/D3/D10 picks, ledger Q1–Q5".
- **MEDIUM** — D4: the list of fixtures being replaced is a perishable list of current members, and it is plan-level detail the exploration fence excludes.
  - Evidence: it names `newRecordFixture`, `newRecoverFixture`, `newRunFixture`, `newBeginFixture`, "the five scratch-repo scenario rigs", `newVerbsFixture` and others. The prose rule says not to pin a specific that can go stale, and Step 2 says not to research existing patterns exhaustively.
  - Fix: say "every hub, scratch-repo and seed fixture builder in the package". Move the names to `relevant.md` or the support log's Turn 1. Acceptance criterion 4 already states the requirement without them.
- **LOW** — D7: the clause about the duplicate `Regression330` tests in two named files pins one past finding at file level. Plan-Write computes that.
  - Evidence: D7's general rule ("pins one past finding a row or flow now covers") already covers it.
  - Fix: drop the sentence.
- **LOW** — D2's rationale: "moving already-pure functions would churn code with no test gain" argues against an option that was not chosen. Rejected alternatives belong in the support log, which already has the matching bullet.
  - Fix: keep only "The fabric method moves exactly the rules whose tests need git."
- **LOW** — the third `## Open risks` bullet repeats D9.
  - Evidence: D9's rationale already says "Turning `fakeGit` tests into real-git flows can add git calls, so a rise is allowed only stated". D9's decision text sets how a rise is handled.
  - Fix: drop the bullet, or keep it in D9 alone.
- **LOW** — `## Constraints` restates rules the decisions already cite, and two bullets add no constraint specific to this task.
  - Restated: "drives D3" restates D3's rationale. The leaf-packages bullet restates D1.
  - No task-specific constraint: `PATTERN-code-conventions: doc.go documents only its own package` and the generic test-economy bullet.
  - Fix: keep the bullets that constrain this cut: test-speed, test-isolation, test-only-code, the file-length bound on `recoverbatch.go`, refusal-way-forward, and the exported-API bullet for `shedfake`/`envkit`. Cut or merge the rest.
- **LOW** — Scope's last Out bullet ("Rules that a lower package owns… their tests stay there") repeats D7's "re-checks a rule a lower package tests" from the other side. It should be said in one place.
- **LOW**, other, not leanness — Acceptance criterion 7 ends "the review checks a sample of deleted tests against them". That is a review check, so it should open with `Review:` as the spec requires. A sample is also a weak check of "No rule is left untested".
- **LOW**, other — Notes for the plan writer, "Measure D9's before figures on the merge base before the first card edits a test", partly conflicts with D9. D9 takes the tier1 "before" figure from the package's baseline, which needs no measurement on the merge base. Only the line and test counts come from the merge base. Fix: make the note match D9, or drop it.
- **LOW**, other — Acceptance criterion 2 says the existing CLI tests "pass unchanged in meaning". A reviewer cannot check that. Fix: "pass, and no kept test's expected value changes".

No further tool calls were made.
