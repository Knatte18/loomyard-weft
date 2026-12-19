```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find what reads or asserts it and check whether the diff left any of it wrong.

**Per change, the set found, and whether it is covered**

1. **`template.yaml` `orch_wake_batched` default: `landing,lym-settle` → `lym-settle`.**
   - Reader: `reportflush.go:53-64` `deliversBatched` reads `cfg.OrchWakeBatched` from the dobby's own stacked config. When nothing sets the key, the template fills it. Covered.
   - Layering (`pattern/PATTERN-config-layers.md`): a hub base file is sparse and holds tuned units only. The only seed-only modules are `models` and `profiles` (`configreg.go:192,195`), so the `template-base` handling never applies to beam. Nothing in Go code writes `orch_wake_batched` into a file. So a hub that never tuned the key gets the new default, and a hub that tuned it keeps its own value. That matches the summary's design decision. Covered.
   - Reinterpretation: this is a change of default, not of meaning, so PATTERN-config-layers asks for no `configreg.Reinterpretation`. Covered.
   - Tests:
     - `config_test.go:56` pins the new default (in the diff). Covered.
     - `reportflush_test.go:45,65`, `piecer_test.go:49,67` and `triageagent_test.go:320,354` set their own explicit values and do not read the template. Not affected.
   - Docs:
     - `docs/overview.md:2622-2624` is updated in the diff. Covered.
     - Lines 2643, 2652 and 2701 say "batched as `beam.orch_wake_batched` decides", with no default stated, and the row at 2855 names no default. All still correct.
   - Code comments: `doc.go:520-545`, `nudge.go:170`, `piecer.go:510`, `triageagent.go:325`, `beamsetting.go:7,64`, `stopclass/actions.go:100` and `landingshed/finalize.go:890` name no default value. Still correct.
   - Skills: `plugins/ly/skills/board/SKILL.md:318` only mentions `land_notice` and states no batching. Still correct.
   - A search of docs, contracts, plugins and internal for any other statement that landings are batched found none.

2. **`template.yaml` `land_notice` key comment, new wake clause.** No test or other text asserts the comment. Its key names are written in full (`beam.orch_wake_batched`), so PATTERN-config-key-names holds. Covered.

3. **`autonomyfold.go` `haltsChangesLine` text.** Its only use is `autonomyfold.go:212`, in the `ReinterpretAutonomyTwoLevels` flagged lines that a hub reconcile walk mails once. A search of `internal` for the old text ("landings and lym settles", "ships as landing,lym-settle", "operator halt now run there") found no `_test.go` asserting it. Covered.

4. **`contracts/orchrole/orch-role.md:271-272`.** "Your own worktree" means the orch's worktree, and that is the parent worktree whose dobby `deliversBatched` reads (scope in `reportflush.go:68-70`). It agrees with overview line 2622. Covered.

5. **`config_test.go` row renamed.** It is a row rename, not a new test, and no other file refers to the row name. Covered.

**Rubric items**
- Declared PATTERN changes: none are declared in the directive, and the diff does not touch `PATTERN.md`. Nothing to raise.
- Commit messages and departures: there is no `Pattern-Departure:` or `Loosened-Check:` trailer. The `Root-Cause:` trailer on `d9dbeb1bb` names the default as the defect, and that is the value the diff changes. Nothing to raise.
- Stencil wording: the diff changes no stencil.

**Findings**

None.

**Tool calls**
1. A grep for `orch_wake_batched` and `landing,lym-settle` outside Go files, plus `land_notice` and landing-notice lines in `overview.md` and `doc.go`. My context lacked the non-Go and doc readers beyond the ones already read.
2. A grep for any statement that landings are batched in docs, contracts, plugins and internal, to find stale wording of the default that the earlier key-name searches would miss.

I created no throwaway repository.
