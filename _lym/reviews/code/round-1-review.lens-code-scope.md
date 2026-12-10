```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens over the diff `0db4cff39..HEAD`, judged against the decision record's `## Goal`. The record has no `Added after Discussion` entries.

**Decisions (goal points)**
- G1: remove the `code-tests` lens from the Code perch, for every recipe with a Code perch.
- G2: run the Code perch for one round, for every recipe with a Code perch.
- G3: keep the reviewer models as they are.
- G4: update the docs and tests that state the lens set or the round count.

**Per change**
- C1: `internal/lenses/template.yaml:443-447` and `internal/lenses/sets/csharp.yaml:51-55` drop `code-tests` from `review-code`. Traces to G1.
- C2: `docs/dotnet-hub.md:243-248` drops `code-tests` from the example fan. Traces to G4, forced by C1.
- C3: `internal/lenses/config_test.go:374,392` changes the fan count to 3 and the order, and `:418-419` adds the `code-tests` exemption to `procedureLenses`. Traces to G4, forced by C1. The lens no longer sits in a review fan, and `emphasisLineGaps` would fail it without the exemption.
- C4: `internal/runprofile/template.yaml:74,76,91,93` sets solid's and wide's darn and sampler blocks to 1/2. Traces to G2.
- C5: the comment at `internal/runprofile/template.yaml:10`, the line at `internal/runprofile/doc.go:27`, and the comment and table at `internal/runprofile/runprofile_test.go:98,134-135`. Traces to G4, forced by C4.
- C6: the planted-fixture constants and expectations in `internal/configcli/configcli_integration_test.go:441-478` and `internal/hubreconcile/ensure_integration_test.go:464-586`. Forced by C4, since solid's darn block now reads as light's.
- C7: the comment and expected budgets in `internal/loomcli/riskbudget_integration_test.go:23,72,134,181-186`. Forced by C4, since wide's darn block changed.
- C8: the preamble status and outcome in `docs/research/arras-code-perch-yield.md:7-10`, and the index outcome in `docs/research/README.md:61`. Forced by acting on the study under PATTERN-research-preamble.

**Per decision**
- G1 is built by C1. tapestry, arras, darn and sampler all take their Code-Review fan from `review-code` (the default `loomengine/template.yaml:20` `reviewer_fan: ["review-code", ""]`), so every recipe with a Code perch is covered. No other shipped lens set overrides `review-code`.
- G2 is built by C4. tapestry and arras were already at 1/2 in every profile, and speed's darn and sampler blocks at 0/1 are already under one round. docs, research and driver were already at 1/2. A run without a profile takes the `loom.code.max_bounces: 1` default (`loomengine/template.yaml:27`). Every starting profile now ends at one Code round.
- G3 is preserved: no hunk touches a `reviewer_model` or `fixer_model` value.
- G4 is built by C2, C3, C5, C6 and C7.

**Findings:** none.
- Every change traces to a goal point or is forced by one.
- No commit carries a `Pattern-Departure:` trailer, and none is needed.
- Every goal point has a change that builds it.

Notes outside my lens, for the handler: `internal/lenses/config_test.go:722` still lists `code-tests` in a `remove:` fixture. This is harmless, because the lens stays defined. Hard cap 2, as opposed to 1, is the summary's stated design choice, and the goal's "one round" is met by `max_bounces: 1`.

Tool calls: none. Throwaway repositories created: none.
