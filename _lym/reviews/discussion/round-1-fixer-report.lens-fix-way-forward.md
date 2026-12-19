```yaml
lens: fix-way-forward
outcome: reported
```

Task: check, as the fix-way-forward lens, that each step, fallback, row or test the fix added can be carried out and makes progress.

**[MEDIUM] D7's fallback can read the cut's own after-change row as the "before" figure**
- Changed text: D7, "A package whose before call left no such row states the newest `tier1` row of `lym gate report` without `--slug`, with that row's measured time and host, and D6 judges it against that row."
- Summary: Dropping `--slug` does not filter out this run's own records. By the time the change description is written, the newest `tier1` row for a package can be one of this run's card or batch gate calls made after the cut started. D6 would then compare the after figure against a post-change figure, or against itself, so the fallback does not reach a before figure.
- Evidence:
  - `lym gate report --help`: "`--slug` keeps one slug's records" and "package_costs gives each Go test package's … newest cost". Without `--slug` it reports the newest row across every slug, this one included.
  - The review's F5 issue: "The cut's own card and batch gates write newer `tier1` rows for the six packages."
  - The fallback needs a bound, for example a row measured before the run's first change, or a row from another slug.

**[MEDIUM] D7 and the plan-writer note disagree about who records the before rows and when**
- Changed text:
  - D7: "Right after that call the run copies each package's before row … into the change description's figures, before any card runs".
  - Notes for the plan writer: "D7's before costs need a whole-package `tier1` gate call before the first card that changes the six packages, and the card that makes it records the before rows as D7 says."
- Summary: The note has a card make the call and record the rows, but D7 says the copy happens "before any card runs". The planner cannot satisfy both.
- Evidence: the two quoted sentences. D7's own trigger is "before its first change to them", not before any card.

**[LOW] D2's way forward for an unstageable rule names a flow D4 may not hold**
- Changed text: D2, "A rule whose branches cannot be staged so keeps its flow test (D4) and gets no row."
- Summary: D4's `shedadapters` Bouncer flows are "one round from review to clear and one through escalation to a settle". An unstageable settle-path rule, such as the hard-cap retire path or the soft-cap previous-round reads, has no flow there that is named as keeping it. Under D5 its narrow test is still deleted as "covered", so the rule can end up in no test.
- Evidence:
  - D4's `shedadapters` bullet.
  - D5 Deleted: "A narrow test whose rule a row of D2 or a flow of D4 covers."
  - Possible fix: say the rule keeps its existing test, or becomes a row of a named D4 flow.

Tool calls:
- `lym gate report --help`: to confirm how `--slug` filters and what `package_costs` reports, which my context lacked.
- grep `type Deps` in `internal/sheddriver`: to confirm the optional groups the new nil-group rows name exist. They do, at `drive.go:50`.
- grep `Bounces` in `bouncer.go`: to confirm the seam D2's new text names exists. It does, at `bouncer.go:157`.

I created no throwaway repository.
