```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged each review proposal the fixer applied as proposed.

Proposals checked: F1, F2, F3, F4, F5, F6, F7. F8 was applied with the fixer's own wording, so it is out of this lens.

**[MEDIUM] F3's "one row per optional `Deps` group" drops a no-group row today's test holds and requires one for a group that doesn't exist**
- Changed text: D4's `sheddriver` bullet ("with one row per optional `Deps` group left nil that pins the stop meeting the later rows unchanged, as `PATTERN-shed-driver` states") and the D4 criterion ("the `sheddriver` flow holds a nil-group row per optional `Deps` group").
- Evidence:
  - `pattern/PATTERN-shed-driver.md:42-43` names `Arbiter`, `Verify`, `HandOver` and `Tamper` as the optional groups, and `CommitRecords` as an optional closure.
  - `internal/sheddriver/drive.go` declares `Arbiter` (:102), `HandOver` (:104), `Tamper` (:106) and `CommitRecords` (:96), but no `Verify` field.
  - `TestGoDriver_Settle`'s no-group rows are `noArbiter, noHandOver, noTamper, noCommit` (`internal/sheddriver/drive_test.go:264`), and `noCommit` is used at :911 and :1246.
- Case 1: a cut that keeps rows for `Arbiter`, `HandOver` and `Tamper` and deletes the `noCommit` row meets the new criterion. That loses the nil-`CommitRecords` case, a run-state record that `PATTERN-shed-driver.md:45-47` covers ("A nil group or closure … only removes rows").
- Case 2: read literally against the PATTERN list, the criterion asks for a `Verify` row, which no `Deps` field lets anyone build.
- Suggested change: word it as one row per optional group or closure on `Deps` that the driver wires today, the nil `CommitRecords` included.

**[LOW] F5's "before any card runs" contradicts the Notes bullet F5 extended**
- Changed text: D7 says "Right after that call the run copies each package's before row … before any card runs". The Notes for the plan writer now say "the card that makes it records the before rows as D7 says."
- Evidence: under the Notes, a card makes the before call and records the rows. So a card has already run when the copy happens, and "before any card runs" cannot hold as written.
- Suggested change: "before any card that changes the six packages runs".

No other proposal produced a concrete breaking case:
- F1: the `Bounces` seam exists (`bouncer.go:157`, called at :1629) and `LiveRed` exists (:261).
- F2, F4, F6 and F7 are consistent with D5, D2 and D6 as changed.

Throwaway repositories created: none.

Tool calls:
1. Grepped `bouncer.go` for `Bounces`/`LiveRed` and printed the `Deps` struct span of `internal/sheddriver/drive.go`: my context lacked whether the seams F1 names and the `Deps` groups F3 relies on exist.
2. Read the rest of the `Deps` doc lines, the "optional" lines of `PATTERN-shed-driver.md` and the `Bounces` call sites: my context lacked the PATTERN's list of groups.
3. Read `PATTERN-shed-driver.md:40-50` and grepped the `Deps` fields and the `drive_test.go` no-group flags: my context lacked the exact group and closure split, and the current test's no-group rows.
