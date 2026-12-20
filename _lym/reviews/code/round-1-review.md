---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/gatecli/scopes_integration_test.go:577
    summary: No test now catches a pass recorded as green after an uncommitted edit made during the run
    fix: "In TestGateTest_ScopeFlows, add an f.step beside the one at line 577 whose tier0 command appends ` && echo more >> docs/note.md` with no commit, runs f.real(t, \"--all\"), wants exit 0 and wants readGreen(f.greenPath).Entries empty. An f.step call adds no literal Run call, so the package's test count stays. Unverified, since nothing was run: that the step passes as written, and that it fails once stillOnTree in internal/gatecli/green.go passes false for its dirty argument."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: decision
    location: internal/gatecli/scopes_integration_test.go
    summary: Assertions the answer key asks to drop are gone with no Loosened-Check trailer or with one naming no measured cause
    fix: "Leave the removals in place and defer this finding to the run's parent, who accepts them or names what to restore. They are: the printed narrowed line of an explicit-target marked call (commit 494f7201b, no trailer); the NoApproval way-forward words and the farm shortage row's recorded shortage (commit 31acab23f); the fixed phrases of gateLoadRefusal (commit 6331fab31); the heading order, title, empty-report `no data` and `- sleep: ` checks of the two render tests (commit 291751248)."
    origin: handler
  - id: F3
    severity: LOW
    class: consistency
    location: internal/gatecli/farmroute_integration_linux_test.go:146
    summary: The fallbackCase field wantShortage is never set since the shortage row was removed
    fix: "Delete the wantShortage field, replace `end.shortage != tt.wantShortage` at line 524 with `end.shortage != \"\"`, and drop tt.wantShortage and its format verb from the failure message below it."
    origin: lens:code-affected-set
  - id: F4
    severity: NIT
    class: consistency
    location: internal/gatecli/counters_test.go:111
    summary: The comment describing the boundary field sits above the opening field, which has none of its own
    fix: "In the TestCounters row struct, give opening its own comment (the chunks written after an invocation starts and before the boundary step) and move the `boundary, when set, ...` comment to the line above boundary."
    origin: handler
  - id: F5
    severity: NIT
    class: consistency
    location: internal/gatecore/tiershare.go:21
    summary: Both constant blocks open with iota and then number the remaining constants by hand
    fix: "In each const block of tiershare.go, keep `= iota` on the first constant and leave the following names bare, keeping their comments, so the type and value follow from iota."
    origin: handler
---

### [MEDIUM] Green record after an uncommitted edit is untested

**Location:** `internal/gatecli/scopes_integration_test.go:577`

**Issue:** The diff removes the `TestGreenRunRecordPass` row "an uncommitted edit made during the run records nothing".
`TestStillOnTree` holds the pure rule, and the kept flow step at line 577 commits its edit, so it reaches only the moved-HEAD side.
`stillOnTree` (`internal/gatecli/green.go:692`) reads `verifytree.DirtyPaths` and hands the result to the rule, and no test now drives that read with a dirty worktree.
If it broke, a pass over edited code would be recorded for the start tree, and a later call would carry it.
D5 keeps a case whose break lands wrong code; card 6 asked for the removal on the ground that the recorded-pass row walks the same path, which it does only for a clean tree.

### [MEDIUM] Removed assertions without a measured cause

**Location:** `internal/gatecli/scopes_integration_test.go`

**Issue:** The rubric asks for a `Loosened-Check:` trailer with a measured cause on each removed assertion that no other test holds as tightly.
Commit 494f7201b has none, although its removed step was the check I found on `only.go:125` printing the narrowed line; `TestNarrowedLine` calls `narrowedLine` directly.
The trailers on 31acab23f, 6331fab31 and 291751248 name a covering row or static text, which is no measurement.
The plan's cards ask for each of these removals, so the choice is the parent's.

### [LOW] Dead `wantShortage` field

**Location:** `internal/gatecli/farmroute_integration_linux_test.go:146`

**Issue:** The removed shortage row was the only one that set the field, so the comparison can only expect the empty string.
D5 deletes every fixture nothing reads after the cut.

### [NIT] Comment on the wrong field

**Location:** `internal/gatecli/counters_test.go:111`

**Issue:** The comment opens with `boundary` and sits above `opening`.

### [NIT] Hand-numbered constants beside iota

**Location:** `internal/gatecore/tiershare.go:21`

**Issue:** `SpreadSharedType`, `FilteredShareEmpty` and the two after it repeat the type and a literal value that `iota` would give.

## Rejected

- `TestCardPackageReach`, `TestGreenRunRecordPass` and the budget tests stay top-level `tier1` tests (noted by the code-scope lens): cards 6 and 8 keep them so, and the objection would be to the answer key.
