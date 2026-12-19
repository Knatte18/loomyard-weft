```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision's mechanism run end to end on one concrete case, with the end state checked against the decision's purpose.

**Decisions walked**
- **D1:** loomcli taken as "fold only". The end state depends on D4's fold homes, so it is broken through D4 (finding 1).
- **D2, loomcli:** the resume refusal run through `loomcore.ResumeStepOf` and `NoLiveDriverRefusal`. Held, nothing moves. The bootstrap-heals-origin case in the same flow has no verdict (finding 2).
- **D2, planglyph:** `EncloseAt` where git failed and the answer has the wrong length. Held: the git failure wins and comes back wrapped as itself (`internal/planglyph/repo.go:205-213`, `delta.go:42-47`).
- **D2, burlerengine, review:** a reviewer that died with no run error. Broken: today the assist reports are copied before the outcome check (finding 3).
- **D2, burlerengine, fix:** a twill fixer that reached done, with a fork violation and a failed gate. Broken: the fork-audit fact is not available when the function runs (finding 4).
- **D3:** the burler rig folding `fakeShuttle` into one support file. Held, no new stand-in.
- **D4, loomcli tier1:** `brokerrun`, `resumerefusal` and `smoke_prebootstrap` folded into "the family whose hub shape it shares". Broken: no family shares their hub (finding 1).
- **D4, stencilpins step** in the bad-reed flow: held if placed after the first `start` that seeds the status file (`smoke_prebootstrap_integration_test.go:312-317`). Later re-entries meet `ErrSeedExists`, so the pins stay. Placed before any bootstrap seed (the helper seeds write no pins), `ReadStencilPins` finds nothing (finding 6).
- **D4, planglyph:** the eight tier1 tests folded into two. Held.
- **D5, burlerengine:** a run error of `ErrNotStarted` wrapping `ErrSetupScreen`. Held: the caller's `errors.Is` sends it to the catch-all, and no current test pins that case, so nothing is lost.
- **D6:** the before call, then `lym gate report`. Broken: the record's claim about `--slug` is false, and the read timing is unstated (finding 5).
- **D8:** the `tiersleep_test.go` allowlist entry follows `validateprogress_test.go`. Held.
- **Added entry (parent), redundancy report:** `go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./internal/loomcli`. Broken: the command runs tier0 only (finding 7).

**Findings**

1. **BLOCKING, design, `decision-record.md#D4` (loomcli `tier1` bullet).**
   - Summary: D4 sends each single-case flow to "the family whose hub shape it shares", but three of them use hubs no family uses, so they have no home.
   - Evidence: `brokerrun` and `resumerefusal` use `newWiredPairFixture`, which copies `providerlessHubRegistration` (`internal/loomcli/smoke_helpers_test.go:154-160`). `smoke_prebootstrap` uses `badReedUpRegistration` (`smoke_helpers_test.go:365,384-388`). A grep of `*family*_test.go` finds `pairHubRegistration` only, and neither of those two templates.
   - Effect: the stencilpins step's destination, "the flow that holds the `smoke_prebootstrap` steps after the fold", is also undefined.
   - Fix: name each flow's home, as the record does for `lintfamily`.
2. **MEDIUM, design, `decision-record.md#D2` / `#D4` (loomcli).**
   - Summary: the resumerefusal flow has a second subtest, "bootstrap commits an origin record left untracked". D2 gives it no verdict.
   - Evidence: that subtest enters through `c.wire` and the unexported `c.seedAndCommitBootstrap` (`internal/loomcli/resumerefusal_integration_test.go:68-99`).
   - Effect: after the fold it either breaks D4's exported-surface criterion or loses a run-state guard. Its own doc says an untracked origin record "would permanently fail `fabricengine.Clean`'s first Preflight precondition row".
3. **MEDIUM, design, `decision-record.md#D2` (burlerengine).**
   - Summary: D2's precedence (run error, then outcome, then gate) returns a not-done reviewer before any read. Today `keepAssistReports` runs and sets `result.Assists` before the outcome check, whatever the outcome.
   - Evidence: `internal/burlerengine/review.go:291-295`.
   - Effect: an extraction that follows D2's order changes behaviour, contrary to D2's own bound.
4. **MEDIUM, design, `decision-record.md#D2` (burlerengine).**
   - Summary: the function is handed "the fork-audit error" as a fact, but today `auditFixRound` runs only after the outcome check and under a fix fan, and it logs warnings and sets `base.Forks` and `base.Warnings`. D2's list of reads due next has no audit step.
   - Evidence: `internal/burlerengine/fix.go` (the `concludeFix` body), `internal/burlerengine/cluster.go:940`.
   - Effect: a caller that audits up front logs warnings and fills those fields for a not-done fixer, which today returns `base` untouched.
   - Fix: say that the function computes the audit itself from `ForkAudit` and the lens count (`auditFixRound` is pure), and that the caller logs warnings only when the result says the audit ran.
5. **MEDIUM, design, `decision-record.md#D6`.**
   - Summary: "`--slug` does not filter it" is false. `reportKeeps` drops other slugs' records before `latest` is computed.
   - Evidence: `internal/gatecli/report.go:177-178,269-270,328-333`.
   - Effect: without `--slug`, any later tier1 run on the machine that measures one of the six packages replaces that package's `latest`, so the call's figure can no longer be found. D6 sets no read timing and rules out the filter that would keep it.
   - Fix: read the report with `--slug test-cut-loom-plan` right after each call.
6. **LOW, design, `decision-record.md#D4` (stencilpins step).**
   - Summary: "after a seed" does not name a bootstrap seed. The flow's helper seeds (`seedAndCommitStatus`, `plantStuckAtRecordSeed`) call `loomshed.Seed` directly, write no pins, and make later bootstraps meet `ErrSeedExists`.
   - Evidence: `smoke_helpers_test.go:280-289`, `sharedbootstrap.go:149-176`.
   - Effect: the step holds only if placed after the `start` at `smoke_prebootstrap_integration_test.go:312-317`.
7. **MEDIUM, decision, `decision-record.md#Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package`.**
   - Summary: `-tags integration,tmux` names no tier. `tierSelection` ignores non-tier tags and falls back to tier0, so the report runs tier0 tests only.
   - Evidence: `cmd/testtiming/main.go:217-233` ("Tags that name no tier are ignored; when no tier is left, the selection is tier0"), `cmd/testtiming/redundancy.go:61-69` (a given `-tags` replaces `defaultRedundancyTags = "tier0,tier1,tier2"`).
   - Effect: tier1 tests are skipped, so no tier1 narrow test is ever listed. The after-cut run sees none of the kept tier1 flows, so it cannot be "the proof that no deleted test was the only holder of a rule".
   - Fix: the parent settles it, for example by dropping `-tags` or using `-tags tier0,tier1,tier2`.

**Tool calls**
- Read `smoke_prebootstrap_integration_test.go:312-408` and the precedence sites in `planglyph/delta.go` and `repo.go`, to walk the stencilpins step's position and planglyph's precedence. The manifest held only the subtest names and the planglyph claims.

No throwaway repository was created.
