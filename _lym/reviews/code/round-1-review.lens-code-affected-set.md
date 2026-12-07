```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I traced what calls, reads, asserts or documents it, and checked whether the diff leaves any of that wrong.

**Per change, the affected set and whether it is covered**

1. **`boardengine.HubConfig` is new, and `OpenHub` now goes through it.**
   - Production callers of `OpenHub`: `configcli/configcli.go:846`, `beamcli/deps.go:310,575` and `fabriccli/remove.go:223`.
   - Test callers: `reportcli`, `configcli` integration and `slackcli/wiring_test.go`.
   - Behaviour is unchanged: the config loads, `Path` is set, then `ApplySkipEnv` runs, in the same order as before. The signature is unchanged too. **Covered.**
   - `boardengine/doc.go` names neither `OpenHub` nor `HubConfig`, so no doc goes stale. **Covered.**
   - `Config.BackoffSleep` (`config.go:47-49`, tagged `yaml:"-"`) was already there; `HubConfig`'s doc refers to it. **Covered.**

2. **`landingshed.ParentLockDeps.Sleep` is new, and `newParentGuard` wires it into the guard.**
   - Every `ParentLockDeps{...}` literal uses keyed fields, so none breaks. Literals checked: `landingshed/publish_integration_test.go:56`, `prreview_test.go:708`, `parentguard_test.go:43`, `publish_test.go:91`, `parentalign_test.go:163,849`, `loomcli/landingdeps.go:853`, `shedrecipe/entries_simple_test.go:50` and `testkit/envkit/envkit.go:243`. **Covered.**
   - The production builder `loomcli/landingdeps.go:853` leaves `Sleep` nil, so the real timer still runs. `wiring_seams_test.go` adds `Landing.Lock.Sleep` to `intentionallyNil` with a reason. **Covered.**
   - `parentlock/doc.go:41-45` already describes the Waiter's `Sleep` seam. `landingshed/doc.go` has no seam list that would need the new field. **Covered.**
   - Rule check: `PATTERN-test-speed` § "Time is injectable" says a production interval a test would wait out must be a struct field, never a package-level var. The new seam is a struct field. `PATTERN-daemon-wakeups` holds because production stays on the one-second floor. **Covered.**

3. **`runpusher.BoardDoneWrite` is a new export, and `parentSeams` uses it.**
   - Production reaches it through `parentseams.go:303`, so `PATTERN-test-only-code` holds. **Covered.**
   - `runpusher/doc.go:62-63` describes the done write, and that text still holds. The `parent.go:68` field doc is unchanged and still correct. **Covered.**
   - Consumers of the fixture `parentFixture.deps` all receive the replaced done write: `parentpush_integration_test.go:538` wraps it, `:639` calls it, and the refusal steps run through it. No test drives the production `parentSeams` done write against a live board anymore. `pusher_test.go:49-154` only builds the seams. **Gap: see finding 1.**

4. **Five queue flows are split into two each.**
   - The file headers of `finalize_queue_bisect_test.go`, `finalize_queue_landing_test.go` and `finalize_queue_integration_test.go` (`:1-7`), and the doc of `queueHub` (`:54-56`), were updated or still hold. **Covered.**
   - The `finalize_queue_batch_test.go` header (`:1-7`) says "Each flow" and still holds. **Covered.**
   - The header of `TestFinalizeQueue_BisectsAFailedBatch` (`bisect_test.go:47`) still lists `spentFixerSeats`. Every phase's default deps use it, through `integration_test.go:139` and the `finalizingSeats` embed, so the line stays true. **Covered.**
   - The test names in `docs/research/speed/test-speed-remeasure-2026-12-07/report.md` (around line 247) are a dated measurement report, which the prose rule exempts. **Covered.**

5. **Commit messages and trailers.**
   - The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no assertion was removed, and the removed `clearQueue` call acted on an empty queue in a fresh hub.
   - The figure "about seven seconds" in `12e8664fe` matches the report's measured 7.2 to 7.5 s. **Covered.**

6. **Declared PATTERN changes and stencil wording.** The directive declares no PATTERN changes, and the diff changes no stencil. Nothing to check.

**Findings**

1. **LOW · design** · `internal/loomcli/parentpush_integration_test.go:228-230`
   - Summary: the parent-push fixture swaps the production done write for `runpusher.BoardDoneWrite(f.h.Path, noop)`. The production wiring at `runpusher/parentseams.go:303`, `BoardDoneWrite(hubPath, nil)`, is now only constructed and never driven against a live board. So a wrong `hubPath` in `parentSeams` would pass every test.
   - Evidence:
     - `parentpush_integration_test.go:228-230` replaces the seam.
     - `pusher_test.go:49,65,107,154` only build `pusherDeps`.
     - Before the diff, the `parentSeams` closure itself was driven by the refusal steps.
   - Fix: keep the production `hubPath` in the test by building the seam from the target. For example, give `parentSeams` the backoff sleep as a told value on `Target` or `Deps` instead of replacing `DoneWrite`. Or accept the gap, since `f.h.Path` and the target's hub are the same path in this fixture.

No other member of any change's affected set is left wrong.

**Tool calls**
1. Grepped `runpusher/doc.go`, `boardengine/doc.go`, `docs/overview.md`, `landingshed/doc.go` and `parentlock/doc.go`, plus `PATTERN-test-speed` § "Time is injectable" and the `DoneWrite` uses in the loomcli tests. The manifest had not read the package docs or the full rule text.
2. Read `parentlock/doc.go:36-48` and every `ParentLockDeps{` literal, plus `runpusher/doc.go:55-66`, to check for unkeyed literals and stale doc text.
3. Listed the test files that call `parentSeams` or `pusherDeps(`, to find what else drives the production parent seams.
4. Grepped `pusher_test.go` and `pusher_integration_test.go` for `pusherDeps` and `DoneWrite`, to see whether any test drives the real done write.

I created no throwaway repositories.
