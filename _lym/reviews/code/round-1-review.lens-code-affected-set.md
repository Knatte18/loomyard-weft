```yaml
lens: code-affected-set
outcome: reported
```

**Affected set per change**

1. `internal/beamcli/dobbyintake.go`: `unrecordedOpenIssues` now reads GitHub before loading the board, and the filter moved into the new `unrecordedIssues`.
   - Only caller is `hubIntakeDeps`'s `List` closure (`dobbyintake.go:47`). Covered, since its return shape is unchanged.
   - `boardcli`'s `unrecordedOpenIssues` (`internal/boardcli/intake.go:305`) is a separate symbol with the same name in another package. Unaffected.
   - The `IntakeDeps.List` doc (`internal/dobbyengine/intake.go:36-38`) still says "each issue carries the trust verdict of this fresh read", and the doc of `unrecordedOpenIssues` says the same. Both stay accurate. Covered.
   - The file header in `internal/beamcli/dobbydeps.go:5` names `dobbyintake.go` and stays accurate. Covered.
   - No spec, stencil or fixture names either function, and no PATTERN entry describes the read order. Covered.
2. `internal/beamcli/dobbyintake_integration_test.go` is new.
   - It reaches into `hubissues` through hand-written `hubissues.IssueRead` values (diff `002`, lines 157-162).
   - The rule document `pattern/PATTERN-test-stand-ins.md` ("Standing fakes", "No change adds a stand-in this rule forbids") lists standing fakes in the inventory.
   - The inventory's `beamcli` section (`docs/research/no-fake-other-modules/loom-landing.md:149-159`) gains no row for that stand-in. **Not covered.**
3. `docs/research/no-fake-other-modules/mail-board.md` gains two `dobbyengine` rows.
   - The verdict vocabulary is defined in the index, `docs/research/no-fake-other-modules.md:37-42`. The `List` row breaks it (finding 2).
   - The index's area table (`no-fake-other-modules.md:45`) holds no counts, so nothing there goes stale. Covered.
4. Commit messages, departures and declared PATTERN changes.
   - The range's three commits carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
   - The change fixes no bug and loosens no existing test, so it owes none.
   - The directive declares no PATTERN changes, and no stencil changed. Covered.

**Findings**

1. MEDIUM, consistency, `docs/research/no-fake-other-modules/loom-landing.md:149`. The new beamcli test adds hand-written `hubissues.IssueRead` values, which stand in for `hubissues`' output and trust verdict, but the inventory's `beamcli` table has no row for them. The stand-ins rule tracks every standing fake through this inventory. Evidence: diff `002-internal-beamcli.diff:157-162`; `pattern/PATTERN-test-stand-ins.md:81-85`; `loom-landing.md:151-159`.
2. LOW, consistency, `docs/research/no-fake-other-modules/mail-board.md:133`. The `intakeHarness` `List` closure row reads `external`, but the closure stands in for `beamcli`'s recorded-issue filter over `boardengine` as well as for GitHub. The index defines `external` only for "something outside the repository", and the row's own replacement text says the board filter is driven in `beamcli`. The board half fits `real`, so the row should split the verdict or name both halves. Evidence: `mail-board.md:133`; `docs/research/no-fake-other-modules.md:37-42`.

Tool calls:
1. grep for `unrecordedOpenIssues`, `unrecordedIssues` and `dobbyintake` across code and docs, plus the inventory index's dobby lines: to find callers and docs outside the diff.
2. Read `docs/research/no-fake-other-modules.md:1-60`: the verdict definitions and index table were not in context.
3. grep the inventory files for the `beamcli` and `hubissues` sections: to find where a beamcli stand-in is inventoried.
4. Read `docs/research/no-fake-other-modules/loom-landing.md:149-170`: the `beamcli` inventory table was not in context.

I created no throwaway repositories.
