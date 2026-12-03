```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I found what reads or describes it and checked whether that is still correct.

**Affected set per change**

- **`farmRoute` renamed to `farmBar`, returning a reason string:**
  - Go callers: only `run.go:612` (`runGreenAware`). Covered.
  - Tests: `farmroute_test.go`, renamed to `TestFarmBar`. Covered.
  - Docs: `docs/research/farm-dotnet-live-trial.md:27` cites `farmRoute` by name. Under `PATTERN-research-preamble`'s "leave the rest of the report as it was", that report's body may stay as it is. Its preamble and index entry are a different matter (finding 1).
- **New stderr line `gate test: <label> runs on this machine, not the farm: <bar>`:**
  - It reuses the form of the existing fallback line at `run.go:635`. The summary's "same line" claim holds.
  - `farmdotnet_integration_linux_test.go:224` asserts this line is absent. It does that only for a tier the farm can take, so it stays correct. Covered.
  - `farmmodules_integration_linux_test.go:187` asserts the fallback cause, which the diff leaves unchanged. Covered.
- **When the line prints (`asksForFarm`) and the `doc.go:509-510` prose describing it:**
  - The doc says a call whose `beam.gate_host` names the farm prints the line, for example for `gate.farm.enabled` being false.
  - The code doesn't do that. `placeOn` is only resolved when both farm keys are set (`run.go:198-199`), so a `beam.gate_host: farm` call with the farm off prints nothing. Not covered (finding 2).
- **New key leaves in `keynames.go` (`counter`, `results`, `shared_build`, `farm`):**
  - They match the yaml tags in `gateslot/tiers.go:91,92,98,102`, so the reason texts name real keys.
  - `gateslot` itself keeps literal `"counter"` and `"results"` in its refusals at `tiers.go:306-326`. That literal is now declared in two packages (finding 3).
- **Study the change acts on: `docs/research/farm-dotnet-live-trial.md`, fault 1 (the silent shared_build run). This is the board entry's own "Seen" source.**
  - The preamble still reads `status: open` and `outcome: open; nothing has yet acted on the study.`
  - The index entry at `docs/research/README.md:240-241` says the same. Not covered (finding 1).
- **Commit messages:** the `Root-Cause:` trailer names the bool-only return, which is the defect the diff removes. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. Covered.
- **Declared PATTERN changes:** none are declared, so there is nothing to land.
- **Stencils and specs:** none mention `farmRoute` or this line.

**Findings**

1. **BLOCKING, consistency.** Location: `docs/research/farm-dotnet-live-trial.md:3-10` and `docs/research/README.md:240-241`.
   - Summary: the diff acts on the study's fault 1, but leaves its preamble and index entry saying nothing has acted on it. `PATTERN-research-preamble` says "A change that acts on a study … updates the report's preamble and its index entry in the same change".
   - Evidence: the study's preamble at `farm-dotnet-live-trial.md:7-9`, its fault 1 at lines 26-30, the index entry at `README.md:241`, and the rule at `pattern/PATTERN-research-preamble.md` (the "A change that acts on a study" line).
   - Fix: update the preamble's `outcome` (and `status`, if it changes) and the index entry's outcome line. They should say the gate now prints why a `shared_build` tier stays local under `--host farm`, that a shared build on the farm and fault 2 (`dotnet` will not start on the farm) are still open, and they should name the commit.
2. **MEDIUM, consistency.** Location: `internal/gatecli/doc.go:509-510`.
   - Summary: the doc says a call whose `beam.gate_host` names the farm prints the line, citing `gate.farm.enabled` being false as an example. That combination prints nothing, because `placeOn` stays empty when the farm keys are unset. Only `--host farm` reaches those two reasons.
   - Evidence: `run.go:198-199` (`placeOn` is set only when `cfg.Farm.Enabled && cfg.Farm.Listen != ""`), `farmroute.go:166-167` (`asksForFarm`), `run.go:495` (the `placeOn` field comment). The second commit's message makes the same claim.
   - Fix: narrow the doc to say a `beam.gate_host` of farm counts only while the farm is on, or resolve the host for the line when the farm keys are unset.
3. **LOW, consistency.** Location: `internal/gatecli/keynames.go:28-29`.
   - Summary: `tierCounterLeaf = "counter"` and `tierResultsLeaf = "results"` repeat key names that `gateslot` already writes as literals in its refusals. The existing precedent for a shared tier leaf, `gaterun.TierMemoryMBLeaf`, is declared once and referenced from both packages. `PATTERN-code-conventions` asks for a stale-able name to be one named constant declared once.
   - Evidence: `gateslot/tiers.go:306,308,320,323,326` and `gatecli/keynames.go:24,28-31`.
   - Fix: declare the leaves once, as `gaterun` does for `memory_mb`, and reference them from both packages. Or drop this finding if the handler judges `gateslot`'s literals to be existing debt the diff doesn't touch.

**Tool calls**

1. Grepped for `farmRoute` across `.md`, `.go` and `.yaml` files, read `doc.go:495-520`, and listed the docs that mention `shared_build`. Context lacked any search outside Go and the doc.go text around the hunk.
2. Read the study's preamble and fault list, its index entry in `docs/research/README.md`, the farm and host mentions in `docs/dotnet-hub.md`, and `pattern/PATTERN-research-preamble.md`. Context lacked the study and the preamble rule's background.
3. Read `farmdotnet_integration_linux_test.go:190-230` and grepped for `gate_host` and `--host` in two docs. Context had only that test's match line, not which tier it sends.

I created no throwaway repositories.
