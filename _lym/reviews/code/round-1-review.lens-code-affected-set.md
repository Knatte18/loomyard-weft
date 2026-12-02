```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches. I found no findings.

**Per change, the affected set I found:**

1. **`shuttleengine.Spec.RowName`** (new field)
   - Reader: `claudeengine.Prepare` → `sessionKind` (`claudeengine.go:297`). Covered.
   - `OpenLaunch` builds from `OpenSpec`, which has no row, and passes `""` (`command.go:517`). Covered, and it matches the order in the decision record.
   - Docs that call the kind a row name, all still accurate:
     - `claudeengine/doc.go:167`
     - the `--kind` flag help at `claudecli/cli.go:245`
     - `ledgerEntry.Kind` at `sessionledger.go:47`
     - `docs/reference/claude-accounts.md:179`, which says only "kind of session"
   - The other engines have no status line, so `PATTERN-engine-parity` has nothing new to carry. Covered.

2. **`sessionKind` signature** (new `rowName` first)
   - Both callers were updated (`claudeengine.go:297`, `command.go:517`).
   - Existing tests are unaffected because their launches carry no row:
     - `command_test.go:773` expects `'explore'` for `OpenLaunch`.
     - `accountenv_test.go:235` expects `'session'`.
   - Covered.

3. **`seatengine.Table.RowName`**, copied by `seatSpec`
   - The multi-LLM producer sets it on every sourced and constructed table: `entries_multillm.go:104`, the `NewMultiLLMProducerSourced` callers in `shedrecipe`, and `driftengine` `expect.go:246` / `verify.go:1104`, where the name is `row.Name` per `entries_drift.go:127,199`.
   - The landing fixer tables are set directly.
   - The `shuttleparity` tables leave it empty, which is correct since no row runs them.
   - The direct probes (`driftengine/verify.go:644`, `burlerengine/resume.go:43`) start no session.
   - `multillm_test.go` was updated, and its assertion got tighter, not looser.
   - Covered.

4. **`gatefixer.Spec.RowName`**
   - Set by `loomcli/gatefixer.go`, `weaverengine/verify.go` and `websterengine/verifyfixer.go`.
   - `gatecli/detachfixer.go:293` leaves it empty for a detached run; the change description says so. Covered.

5. **`BouncerConfig.Name` doc** (now the row name and the session kind)
   - Its one builder, `entries_bouncer.go:326`, sets `row.Name`. The "never compared, parsed, or used for control flow" clause still holds. Covered.

6. **`burlerengine.RunOpts.RowName`**
   - Set in `NewBurlerReviewProducer` / `NewBurlerFixProducer`, whose callers in `entries_burler.go:190,318` pass `row.Name`.
   - `burlercli/run.go:181` (standalone) and `shuttleparity/seats.go:347` leave it empty, as the change description says. Covered.

7. **`weaverengine.RunDeps.RowName` / `websterengine.RunDeps.RowName`**
   - Set in the `shedadapters` constructors, which `loomshed` reaches with `w.name`; that name is `row.Name` per `entries_weaver.go:71` and `entries_simple.go:179`.
   - `loomcli/wiring.go:789,907` builds the deps and goes through those constructors.
   - `webstercli/run.go:24` is standalone and leaves it empty, which the change description names.
   - The `shedfake` fixtures are test-only.
   - Covered.

8. **`weaverengine.attemptLaunch.RowName`**
   - Set at the spawn (`run.go:486`).
   - `resume.go:166` leaves it empty, but it only calls `ProbeGated`, which matches on output files and launches nothing. Covered.

9. **`websterengine.State.MasterRow`** (new JSON key `masterRow`, `omitempty`)
   - Written at the Master spawn (`runlevel.go:579`).
   - Read by `recoverbatch.go:365`, `planfixer.go:167` and `verifyfixer.go:243`.
   - No doc or spec lists the webster `state.json` keys; the only `.md` hit is a dated research report.
   - The read and rewrite go through the existing state save, so `PATTERN-tolerant-records` holds. Covered.

10. **Tackler spec RowName**
    - Set after `tacklerSpec` (`tackler.go:274`). `tacklerSpec` itself is unchanged, so `tacklerprompt_test.go` still holds. Covered.

**Repository rules and commits**
- No `PATTERN.md` or `pattern/` change is declared and none lands. Nothing to check under "Declared PATTERN changes landed".
- No commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
- I found no stencil changes in the diff.

**Findings:** none.

One note outside my lens, for the handler: the board entry is labelled `bug`, and no commit in the range carries a `Root-Cause:` trailer. That falls under the rubric's "Root cause of a bug fix" bullet.

**Tool calls**
1. Searched docs and specs for the webster state keys and the kind wording, and counted the readers of `BouncerConfig.Name`. My context did not show whether any doc describes `state.json` keys or `--kind`.
2. Searched specs for `MasterStrand` and `masterNotePaths`, and for the "never compared, parsed" wording. This confirmed no spec lists the webster state keys that `masterRow` would need adding to.

I created no throwaway repositories.
