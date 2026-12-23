```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of issues #519, #516 and #532 (lens code-scope, read-only).

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries, so the goal points are:
- 1a: the cost finding states where and on what the baseline was measured (commit, host class).
- 1b: it states the parent tip's cost for the package when recorded, or the way to get it.
- 2a: the help or the refusal says a passing test's output needs the verbose console logger after `--`.
- 2b: the help or the refusal says tier 3 takes a filter after `--` and no targets.
- 2c: consider a flag that shows passing tests' output.
- 3a: queue longer for the slot, or check without one.
- 3b: the result says clearly when it is the weaker one.

**Per change**

| Change | Traces to |
|---|---|
| `baseline.go`: `FigureSource`, `CountsSource`, `CPUSource`; `foldPackage` takes the pending record | 1a |
| `baseline.go`: `LandedCost`, `Landed` | 1b |
| `budgetrecord.go`: `RiseOrigin`, `LandedFigure`, `Origins`, `originsText`, `sourceText` | 1a, 1b |
| `ratchet.go`: `riseOrigins`; `baselineOf` also returns the tier | 1a, 1b (the callers' extra return value is forced) |
| `budget_test.go`, `baseline_test.go`, `budgetdoc.go`, `gateslot/doc.go`, `PATTERN-test-speed.md` | forced by 1a and 1b |
| `counterkinds.go` `passingOutputWords`; `tiers.go` `filterInPlaceOfTargets`; its test row and `gatecli/doc.go` line | 2a (the refusal already gave the filter form for 2b) |
| `cli.go`: two new help lines | 2a, 2b |
| `cli.go`: removed or shortened help lines | forced by 2a and 2b: the old and new Long both sit at the 2000-byte cap (`maxLongBytes`) |
| `index.go` `NewQueuedIndex`; `typesload.go` `slotWait` func; `loomcli/wiring.go:399` | 3a |
| `parkWaitCap` renamed `callerWaitCap`, with its comment and log text | forced by 3a, which gives it a second user |
| nil default for `slotWait` (2199988d7) | forced by 3a: `wiring_test.go:289` compares the geometries with `reflect.DeepEqual` |
| `scanOnlyFinding`; `loadErr` through `loadTypedReferences` and `memberReferences`; the `deleteorder.go` caller | 3b |
| `failingTypesLoader` replaced by `emptyTypesLoader`; `glyphchain_test.go`; `planglyph/doc.go`; `loom-plan-checks-spec.md` | forced by 3b |

No change traces to nothing.

**Per decision**
- 1a, 1b, 2a, 2b and 3b: built, by the changes above.
- 2c: considered and declined, with the reason in `summary.md`. The entry only asks to consider it, so this is no finding.
- 3a: built for the lightweight `lym loom` verbs only. See findings 1 and 2.

**Findings**

1. **MEDIUM, scope, `internal/loomcli/wiring.go:964`.** The longer queue does not reach the plan gates that decide a loom run's plan.
   - `PlanIndex` in the full wiring is `websterGeom.Index`, built at `wiring.go:684` with `NewSlottedIndex`, so it still waits one minute. Only `wireLightweight` (`wiring.go:399`) got `NewQueuedIndex`.
   - `shedrecipe/entries_gate.go:250` builds the plan gate over that `PlanIndex`. On a busy hub the gate still falls back after a minute, and `loomshed/gates.go` `planGate` passes the plan, leaving `reference-scan-only` in a scratch file and a log line.
   - The goal names `validate-plan`, which is fixed, but its stated problem is "On a busy hub the plan is judged by the weaker scan".
   - `summary.md` says the longer wait applies to "the index `lym loom` builds for its own plan checks" and that only the Webster and Weaver indexes keep one minute. It does not say that the loom plan gates run on the Webster index.
   - Fix: give the full wiring's `PlanIndex` a longer bound, or state in the change description that the run's own plan gates keep the one-minute wait.

2. **MEDIUM, scope, `internal/loomcli/parkwait.go:56`.** For a Codex strand, 3a is reversed: the wait becomes zero.
   - `callerWaitCap` returns `answer.Cap`. Codex's `KeepWarmCaps` returns `0, 0, nil` (`codexengine.go:434`), and `shuttleengine/engine.go` documents a zero cap as "a caller blocks to its end".
   - `typesload.go:175` passes that zero to `context.WithTimeout`, so the deadline has already passed when the acquire starts. This was one minute before the change.
   - Fix: treat a zero cap as a stated longer bound, not as no wait.
   - I read this from the code and did not run it. The correctness lens may report the same defect.

**Tool calls**
- Built the branch's `lym gate test --help` and compared its length with the installed binary's: my context lacked the new text's size against the cap. The installed `lym` printed the old text. The output went to a file in the session scratchpad, `/tmp/claude-1000/s/216438895278/scratchpad/newhelp.txt`.
- Grepped `internal/loomcli` for the callers of `wire` and `wireLightweight`: my context lacked which path each verb takes.

I created no throwaway repository.
