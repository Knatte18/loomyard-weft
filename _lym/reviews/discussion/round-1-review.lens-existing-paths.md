```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced every path the decisions meet in the running code.

**Paths traced, per decision**

- D2, where the hub copy lives: `hubforge.copyTemplate` copies into `tb.TempDir()`, and `waitForFixtureProcessesToExit` scans `filepath.Dir(t.TempDir())`. A pusher whose cwd is under the copy's `_bolt` is therefore inside the scanned root. **Survives.**
- D2, the existing pusher kill: the cleanup already kills a `lym loom pusher` at once, and tier1 tests already call it (`bootstrapheal`, `resumerefusal`, `hubevents`, the bad-reed registration). **Survives.**
- D2, where the cleanup goes: hub copies are made directly at about 26 call sites through `hubforge.CopyRegistered` and `hubforge.CopyHub`. The cleanup lives in `smoke_helpers_test.go` and uses `tmuxkit` and `proc`, so `hubforge` itself cannot run it. **Breaks:** the record does not say where the hook goes (F2).
- D2, the test that pins the cleanup: `TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce` asserts the cleanup that A changes. Its file is in no task's file list, although D7's pusher bar filters it. **Breaks** (F4).
- D3, callers of the guards: `drivewiring.go:262,404`, `arm.go:538`, `arbiter.go:195` and `arbiterconsume.go:22` all go through `settledGuard` or `finalizeGuard` and would keep working through wrappers. `aheadawait_integration_test.go:285` also calls `settledGuard`, and that file is F's. **Breaks D1's disjoint-files claim** (F1).
- D3, guard composition: `settledGuard` composes `aheadCheckGotoGuard` from `aheadwiring.go`, which is D's file and D5 moves its rules. A change to that guard's signature or facts by D lands in `settledguard.go`, which is B's file. **Breaks** (F1).
- D3, the dirt refusal: `landingshed.DirtyParentRefusal` is shared with landingshed's own Finalize (`finalize.go:828`, `finalize_dirtyparent.go:80`). `loomcore` may import only the standard library, so it cannot call it. Moving "the refusals of finalizeguard.go" into loomcore would copy text that landingshed also renders. **Breaks** (F3).
- D3, the settled refusal: only stub strings in `shedarbiter`'s tests read it, so the words survive a move. **Survives.**
- D3, what reaches the guards: no `finalize_queue_*` test calls the guards. Their existing tests, `finalizeguard_test.go` and `settledguard_test.go`, are tier0 already. The move therefore cuts no queue git call. **Breaks D3's rationale** (part of F3).
- D5, D6 and the file-length ratchet: `wiring.go`, `landingdeps.go` and `decision.go` sit on adjacent lines 41–43 of one map in `cmd/lym/filelength_test.go`. D and E each lower their entries while running in parallel. **Breaks D1** (F1).
- D10, the builder cap: B to F only remove call sites, and G sets the cap from its scan. **Survives.**
- D10, baselines: a missing tier1 baseline is judged against the lowest tier covering it, and each landing lowers the baselines it beats. **Survives.**
- D10, `export_test.go`: its exports are used only by loomcli's own tests, so G's removal meets no other reader. **Survives.**

**Findings**

- **F1 — BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D1 (with D3, D5, D6, D7).
  - Summary: D1 promises that B to F change no shared file, but existing paths make them share three files.
    - `cmd/lym/filelength_test.go:41-43`: D5 has D lower the `wiring.go` and `landingdeps.go` entries, and D6 has E lower `decision.go`. These are adjacent lines of one map, edited in parallel.
    - `internal/loomcli/aheadawait_integration_test.go:285` calls `settledGuard`. That makes it one of "the callers of the two guards" B changes (D3), yet D7 gives the file to F.
    - `internal/loomcli/settledguard.go:25` composes `aheadCheckGotoGuard` (`aheadwiring.go:213`), whose rules D5 has D move, so D's change reaches B's file.
  - Evidence: `cmd/lym/filelength_test.go:40-43`, `internal/loomcli/settledguard.go:22-31`, `internal/loomcli/aheadawait_integration_test.go:285`, `internal/loomcli/aheadwiring.go:213`.
  - Fix: give the ratchet entries to one task, or make D and E sequential. Name `aheadawait_integration_test.go`'s guard call and the `aheadCheckGotoGuard` arm as owned by one task.
- **F3 — BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D3.
  - Summary: D3 moves "the refusals" of `finalizeguard.go` and `settledguard.go` into loomcore. This meets three problems in the running code:
    - The dirt refusal is `landingshed.DirtyParentRefusal`, which landingshed's own Finalize renders too. `loomcore` cannot import it (PATTERN-leaf-packages), so the move would split shared wording. The record's own Auto-mode assumption says a rule landingshed owns stays there.
    - The settled arm reads settle records through `shedadapters.SettleLive` and `SettleRoundStart`, which is I/O, and works over `shedengine` and `loomrecipe` types.
    - The guards are already functions over injected facts with tier0 tests, and no queue-family test reaches them. Moving them cuts no queue git call.
  - Evidence: `internal/loomcli/finalizeguard.go:22-38`, `internal/landingshed/finalize.go:828`, `internal/landingshed/finalize_dirtyparent.go:48,80`, `internal/loomcli/settledguard.go:43-80`, `internal/loomcli/finalizeguard_test.go:20`, `internal/loomcli/settledguard_test.go:20`, `internal/loomcore/doc.go`.
  - Fix: drop the guard move from D3, or limit it to stdlib-only pieces such as `segmentWriter` and `latestSkipped`, stated as such. The dirt refusal's wording stays in landingshed.
- **F2 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D2.
  - Summary: "the cleanup every hub copy goes through" does not exist today. Copies are made at about 26 direct `hubforge.Copy*` call sites in the family files. `waitForFixtureProcessesToExit` is a loomcli test helper that `hubforge` cannot call, since `hubforge`'s shared code is out of scope. The record does not say whether A wraps every call site or adds a loomcli copy helper. A wrapper added at each site would also touch B to F's files.
  - Evidence: `internal/hubforge/template.go:447-457`, `internal/loomcli/smoke_helpers_test.go:428-440`, plus the `CopyRegistered` and `CopyHub` call-site list.
  - Fix: name the one loomcli copy helper that A adds and that every family file calls.
- **F4 — LOW, consistency.** Location: `_lym/discussion/decision-record.md` D2 and D7.
  - Summary: `TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce` pins the cleanup A changes and is counted in F's pusher bar. Neither A's nor F's file list names `fixtureprocesses_integration_linux_test.go`.
  - Evidence: `internal/loomcli/fixtureprocesses_integration_linux_test.go:24`, the D7 Files line, the D2 Files list.
  - Fix: name the file under A.

**Tool calls**

1. Grep of the settled and dirt refusal readers, a refusal test scan, and `hubforge.CopyRegistered`'s copy directory: the context lacked the readers outside loomcli and where copies live.
2. Grep of the refusal text in `shedarbiter`, `shedadapters` and `loomshed`, plus the function lists of `pusher.go`, `prepush.go`, `projectrecord.go` and `subjects.go`: the context lacked what reads the settled refusal and where those files' rules sit.

I created no throwaway repository.
