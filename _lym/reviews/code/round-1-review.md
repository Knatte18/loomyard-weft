---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/reedengine/downforcekill_integration_test.go:51
    summary: The pids the force-kill test asserts gone come from paneProcessTreePIDsLocked, the same snapshot code Down uses, so a closure that missed the immune shell would drop it from both and no assertion would name it; the removed reedcli step took its set from an independent list-panes probe.
    fix: "In the payload body at downforcekill_integration_test.go:51, replace `: > %s` (the readyFile write) with `echo $$ > %s`, so the immune shell records its own pid. Change the ready wait at :66 to wait until readyFile parses as a positive integer, then read it into immunePID with strconv.Atoi (failing the test on a parse error). Before Down, assert proc.IsAlive(immunePID) is true; after Down, assert proc.IsAlive(immunePID) is false with a message naming it as the hangup-immune shell Down must force-kill. Keep the existing loop over the engine-derived pids. Unverified: that the test still fails once the force-kill in reapPIDsBy is removed; the reasoning is that the immune shell catches SIGHUP and only SIGKILL ends it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/reedengine/downforcekill_integration_test.go:71
    summary: The removed reedcli step asserted before down that the late child had not yet forked; the new test drops that check with no Loosened-Check trailer in the range, while its doc comment still claims the late child starts after Down's snapshot.
    fix: "After the ready wait and before the call to e.Down() in TestDown_ForceKillsHangupImmunePaneChildren, add: `if _, err := os.Stat(lateFile); err == nil { t.Fatalf(\"late child already forked before Down; want it forked on the hangup, after Down's snapshot\") }`. This restores the removed reedcli check at no looser strength."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:18
    summary: The change description says the moved test's assertions are the same, but the diff drops the pre-down late-child check and takes the checked pid set from the engine's own snapshot instead of an independent probe.
    fix: "Once F1 and F2 land, rewrite line 18 of _lym/landing/summary.md to state what the test asserts: the immune shell's own pid, every pane descendant in the engine's snapshot and the late session member are gone when Down returns, and no late child exists before Down. If F1 or F2 is not applied, name the dropped check or the changed pid source there instead of claiming the assertions are the same."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/lifecycle.go:1111
    summary: The new reapExitTimeout doc calls it an engine's reap timeout, but ReapSession and reapSessionVia use it as their zero-timeout default without building an engine.
    fix: "Replace the first line of the reapExitTimeout doc at lifecycle.go:1111 with: `// reapExitTimeout is the production bound on pane-child and server reaps before force-killing.` and keep the second line."
---

### [MEDIUM] Force-kill test checks a pid set derived from the code under test

**Location:** `internal/reedengine/downforcekill_integration_test.go:51`, `:71`

**Issue:** `pids := e.paneProcessTreePIDsLocked()` is the same snapshot `Down` takes at `internal/reedengine/lifecycle.go:962`.
If `sessionReapRootsLocked` or `descendantClosurePIDs` lost the immune shell, the test's list would lose it too, and the post-`Down` loop would check nothing that names it.
The removed `DownForceKillsSighupImmunePaneChildren` step built its set with `paneProcessTree` (`internal/reedcli/smoke_test.go:314`), a `list-panes` plus `linuxDescendantClosure` walk independent of reed.
An independent pid, the immune shell's own `$$`, restores that independence.

### [MEDIUM] Pre-down check that the late child has not forked is dropped

**Location:** `internal/reedengine/downforcekill_integration_test.go:71`

**Issue:** The removed step failed with "late child already forked before down; want it forked after down's snapshot" when the late file existed before `down`.
The new test has no counterpart, and no commit in `4dc99a25d..HEAD` carries a `Loosened-Check:` trailer.
Forking in the SIGHUP handler makes an early fork unlikely, but the doc comment at `:37` still claims the ordering, and nothing asserts it.

### [LOW] Change description claims the moved test's assertions are unchanged

**Location:** `_lym/landing/summary.md:18`

**Issue:** "The assertions are the same" is not borne out: F2's check is gone and F1's pid source changed.

### [LOW] reapExitTimeout doc misdescribes a reader

**Location:** `internal/reedengine/lifecycle.go:1111`

**Issue:** `reapSessionVia` (`internal/reedengine/overlay.go:264-266`) defaults a zero timeout to `reapExitTimeout` and builds no engine, so "an engine's reap timeout" is wrong for that reader.

## Rejected

- `deferHubRelease`'s `os.Chdir` in parallel `TestSmokeTeardown` steps (lens:code-affected-set): pre-existing. The helper is already registered by many parallel tests across `internal/reedcli` (`smoke_staterecovery_test.go`, `smoke_lifecycle_test.go`, `smoke_resume_test.go` and others), and `TestSmokeTeardown` itself was already parallel with them; the diff adds no new kind of exposure.
- `TestSessionReapRoots` doc naming "the full reapExitTimeout" (lens:code-affected-set): still true, since `NewOver` sets every production engine's `reapTimeout` to `reapExitTimeout` (`internal/reedengine/lock.go:132`).
- `reapTimeout` field doc naming "a test of the force-kill" (lens:code-affected-set): the repository's own rules hold no bar on that wording, and the rubric checks the repository's standard.
- Scope: every change traces to the Goal's event-wait or parallel-rows idea, or is forced by such a change (lens:code-scope reported none).
- Correctness: the payload's SIGHUP timing, the shared reap deadline, `proc.IsAlive` versus `processGone`, and per-hub cleanup order all hold (lens:code-correctness reported none).
- Merge danger: the diff changes tests and one unexported field set to its old value, with no record, config or outward change, so `two-way` and blast radius `reed` hold.
