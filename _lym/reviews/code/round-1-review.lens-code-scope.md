```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Goal points (decision record alone, no `Added after Discussion` entries)**
- G1: the question in a stop's post belongs to the halt the post names.
- G2: when no agent wrote a question for that halt, the post gives the halt's own reason and its report. In the reported case, that means the options in `.lym/loom/Finalize-fixer-report.md`.

**Changes, each with what it traces to**

| Change | Traces to |
|---|---|
| `Deps.Closed` and the skip of handed-back attempts in `Call.Settle` (`internal/shedarbiter/call.go`) | G1 |
| Loom's `Closed` wiring (`internal/loomcli/arbiter.go`) | G1 |
| Batten's `Closed` wiring in `loadedArbiterDeps` (`internal/battencli/drive.go`) | Forced: `Settle` calls the new field unconditionally, and batten drives the same call |
| `HandedBackSince` and `handedBackAfter` in `settle.go`, with both tackler wirings and `attemptClosed` moved onto them | Forced: the arbiter needs the rule the tackler already had. The old copies are replaced and behaviour is unchanged |
| `drive.go` ratchet entry 1035 to 1030 | Forced by the shrink, as `PATTERN-file-length` requires |
| `Reason:` clause in the run-stopped notice (`drivehandback.go`) | G2 |
| `Reason:` clause in the question notice (`drivehandback.go`) | G2: an arbiter refusal, a spent budget included, posts through this form with a question the driver wrote. An agent's own question gets the clause too, through the same format string |
| Help text, doc comments and the `doc.go` files of loomcli, shedarbiter and sheddriver | Forced by the G1 and G2 changes |
| Rerun row, pair-hub subtest extension and rename, `arbiter_test.go` stub, hand-back test assertion | Forced: tests of G1 and G2 |

**Goal points, each with what builds it**
- G1: the `Closed` test in `Settle`, both recipe wirings and the shared helper.
- G2: the `Reason:` clause in both notice forms.
  - The stop report path was already in both forms.
  - For a fixer escalation, the halt reason itself holds `report: <reportPath>`, set in `internal/landingshed/fixerrun.go` (`haltReason`, `fixerEndEscalate`). The path is `<row>-fixer-report.md`, so the post now leads to the options.
  - Batten's Land and Worktree-Teardown rows replace the driver's line with `RowStopNotice` (`internal/battenshed/rownotice.go:137`). It already carries the reason and the report and never an agent's question, so nothing is missing there.

No change is without a decision, and no goal point is unbuilt.

**Findings:** none.

**Tool calls**
1. Read `RowStopNotice` and `HandBackNotice` in `internal/battenshed/rownotice.go`, and `NotifyParentHalt` in `internal/orchcli/notify.go`. The context held only their callers, and G2 depends on whether they pass the reason through.

No throwaway repository was created.
