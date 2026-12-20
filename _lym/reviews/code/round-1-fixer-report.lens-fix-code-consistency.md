```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the fix-code-consistency check of the fixer's change set.

**Sets I left unchecked:** F4 and F10. I ran no separate search of their sets, and F5 is a decision finding outside the fix. The searches I ran for F1, F3 and F6–F9 led to the findings below.

**Findings**

1. **MEDIUM. F1, `internal/landingqueue/doc.go:18`.** The package doc still says "An entry whose owner is dead and that has no outcome is pruned." `Prune` now spares a `Held` entry (`queue.go`, `current.Outcome == "" && !current.Held && !s.Live(current)`). This twin of the `Prune` doc was not updated, and `Hold` and the kept join time appear nowhere in the package doc.

2. **MEDIUM. F3, `docs/gate-farm.md`.** The farm guide was not updated: only `farmdoc.go` and the change description state that a `--gate finalize` call never falls back.
   - It says of a peer on another build, "The sender's gate runs then go to another peer or stay on its own machine." That is now false for a finalize call unless `beam.gate_host` is local.
   - It has a paragraph for the upkeep key's farm placement, repeated in the file, and none for the finalize key.
   - "A run that falls back to the caller's machine, or is rerun there after the farm gave no verdict" reads as applying to finalize runs too.

3. **LOW. F3, `internal/gatecli/cli.go:305`.** The `host` field comment says an empty value "places an upkeep call as farm and reads beam.gate_host for any other". A finalize call with no `--host` is now pinned to the farm unless that setting is local.

4. **LOW. F3, `internal/beamsetting/beamsetting.go`, the `GateHostAuto` and `GateHostFarmFirst` comments.** They say `auto` sends a run to whichever machine finishes first, and `farm-first` otherwise places as `auto` does. Under either value a finalize call now waits for a peer and never takes local slots in place of a farm attempt.

5. **LOW. F1, `internal/landingshed/finalize_queue.go:25` and `:31`, also `finalize.go:236`.** `upkeepPrune` "drops the entries of dead runs that hold no outcome", "the prune drops a dead run's entry only when it holds no outcome", and "prunes dead entries". All three omit that a held entry stays.

**Tool calls**
- Grep for "leads no batch / lands alone / first gate": needed the F6–F9 set across the whole repository.
- Grep for prune and join-order claims: my context lacked `landingqueue/doc.go`.
- Grep for `gate_host`, `--host` and fallback claims: needed F3's doc set.
- `sed` over sections of `docs/gate-farm.md`: the file was not in my context.
- `sed` over `beamsetting.go` and `cli.go`: neither passage was in my context.

No throwaway repository was created.
