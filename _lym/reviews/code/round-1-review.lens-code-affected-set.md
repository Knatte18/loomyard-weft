```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each changed output, behaviour or signature, I traced its readers, tests, docs and rules.

**Per change, the set found and whether the diff covers it**

1. **`operatorLaunchInTenter` now refuses when the shuttle config does not load** (`internal/claudecli/machine.go:328-331`)
   - Caller `runOperatorSession` (`machine.go:232`) already prints the error through `output.Err`. Covered.
   - The function's doc comment is updated (`machine.go:319-321`). Covered.
   - Package doc `internal/claudecli/doc.go:46`. Covered.
   - `warnOperatorUnconfined` keeps its one remaining caller (`machine.go:337`). Covered.
   - `docs/overview.md:769` says only that the switch starts the operator's session under `tenter run`, and does not describe the new refusal. Not covered (F1).
   - The new test `machine_test.go` pins the refusal. Covered.
2. **New exported `shuttleengine.TentingUnreadable`, with the text moved out of `CodeRunConfinement`** (`internal/shuttleengine/tenter.go:41-58`)
   - Its callers are `CodeRunConfinement` and `operatorLaunchInTenter`. The error text is unchanged, so `gatecli/tenting.go:24`, `hubgeom/coderun.go:17` and the webster `Confine` reader see no change. Covered.
   - The `CodeRunConfinement` doc gains one line (`tenter.go:35`). Covered.
   - `shuttleengine/doc.go:73` needs no change. Covered.
3. **New `testRequest.goNotices`, set only in `runTest`** (`internal/gatecli/run.go:124`, `cli.go:285-287`)
   - Every production `testRequest` route reaches `runTest`, so the field is set from the config on each:
     - `cli.go:120`;
     - `rungate.go:28`;
     - red-first's `runTiers: runTest` (`redfirst.go:272,281`, `redfirstcheckout.go:69`);
     - the farm attempt, which takes the request of the `execution` that `runTest` builds;
     - the detached front, which runs `lym gate test` again.

     Covered.
   - Unit tests that build the request by hand: `copies_test.go:92` and `farmattempt_test.go:177` set the field. Covered.
4. **The `-trimpath` line is gated** (`tierrun.go:228`, `farmattempt.go:593`)
   - `tiers_test.go:790` calls `trimpathLine` directly and is unaffected. Covered.
   - Doc hunks in `gatecli/doc.go:687` and the `tierrun.go` comment. Covered.
   - The `PATTERN-gate-slot` background (lines 16-17, 34-35) talks of the flag, not the line. Unaffected.
5. **The started line is gated** (`run.go:823`)
   - Sole parser `gateslot.ParseStartedLines`, unchanged, so `PATTERN-sole-parsers` holds.
   - Consumers: `hardenLiveRun` (comment updated), `hardenshed.reportRun`, `NewLiveGate` and `campaign_rows.go`.
   - Docs: `gatecli/doc.go:94-96`, `gateslot/doc.go:43-44`, `langtable.go:81`, `gateslot/language.go:29`. Covered.
   - `hardenshed.LiveDeps.Run`'s doc (`internal/hardenshed/live.go:60`) still says "a refusal before any tier ran is LiveRun.Refused". That no longer holds on a hub without Go extras. Not covered (F2).
   - `hardenwiring_test.go:70-87` builds its rows on a Go-hub started line and still holds for Go. Covered.
6. **Commit messages and departures**
   - Both commits carry a `Root-Cause:` trailer that names the defect the diff removes. No `Pattern-Departure:` trailer.
   - The directive declares no PATTERN changes, so there is no declared-entry finding.
7. **Repository rules**
   - `PATTERN-refusal-way-forward`: the refusal names its way forward.
   - `PATTERN-config-key-names`: the key name comes from `keyName(TentingKey)`.
   - `PATTERN-language-table`: the gating rides the row's declared extras kind through `GoExtras`. No hard-coded language.

     All covered.

**Findings**

- **F1**
  - Severity: LOW. Class: consistency.
  - Location: `docs/overview.md:769`.
  - Summary: the overview's paragraph on `lym claude run` and `login` under `shuttle.tenting` does not say that a shuttle config that does not load now refuses the start. The paragraph for gate steps (`docs/overview.md:773`) is also silent on an unreadable switch.
  - Evidence: `docs/overview.md:763,769,773` against `internal/claudecli/machine.go:328-331`.
- **F2**
  - Severity: LOW. Class: consistency.
  - Location: `internal/hardenshed/live.go:60`.
  - Summary: the `LiveDeps.Run` doc still promises that `LiveRun.Refused` means a refusal before any tier ran. With the started line now Go-only, `hardenLiveRun` on a hub without Go extras sets `Refused` from a trailing `ok:false` envelope even after tiers ran. The diff narrowed that promise in `hardenwiring.go:275-276` but left the field's contract here unchanged.
  - Evidence: `internal/hardenshed/live.go:60`, `internal/loomcli/hardenwiring.go:273-279`, `internal/gatecli/run.go:823`.

No throwaway repository created.

Tool calls:
1. Grep of docs, pattern files, stencils and specs for the started line and trimpath text, of the overview for the `lym claude` refusal wording, and a read of the `hardenwiring_test.go` rows. The manifest held none of these readers.
2. Grep of `docs/overview.md` and `pattern/` for `runtime.Caller` and the started line, plus `PATTERN-sole-parsers` for "started", the gate's stdout envelopes, and `live.go` lines 50-70. I needed the `LiveDeps.Run` contract, which the manifest lacked.
3. Grep of `internal/gatecli` for an `ok:false` envelope written after a failed tier. I needed to know whether a run that ran tiers can end in one.
