```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the Goal points that ask for it (code-scope lens).

**Decisions.** The record has no `Added after Discussion` entries, so the Goal's two points are the whole list:
- **G1 (required):** on a hub with no test tier, either drop or reword the writer prompt's one-run allowance, or tell the writer what to do instead, for example that the run is unavailable.
- **G2 (optional):** have `lym gate test --gate darn-write` refuse on such a hub and name the missing tier declaration.

**Per change:**
- **C1** — `internal/gateslot/tiers.go`, `Config.MeasureCall`, returns `""` when the hub declares no tier, with its doc line and the updated `TestConfig_TierUse/MeasureCall` row. Traces to G1: it is the signal the prompt branches on.
- **C2** — `internal/darnengine/spec.go` stops refusing an empty `MeasureCall` for a GateFixed writer; the `TestDarnSpec_Refusals` row is dropped. Forced by C1, since `""` is now a valid input.
- **C3** — `contracts/stencils/darn/darn-fragment-make-change-gated.md`, item 3, branches with `{{- if .measure_call}}` / `{{- else}}`. The else branch says no test run exists and has the writer derive values from the tool's own files and name each unconfirmed value in the change description's design decisions. Traces to G1, the "reword" and "state that the run is unavailable" options. Naming the unconfirmed values is one way of telling the writer what to do, so it is not unrequested scope.
- **C4** — the same stencil moves the shell-process and raw-test-command lines ahead of the branch, so they apply on every hub, and changes "for it" to "for either". Forced by C3: keeping those lines inside the branch would drop them on a hub with no tier.
- **C5** — the stencil's header comment, `spec.go` doc comments on `DarnInputs.MeasureCall` and `DarnTable`, and the comment in `internal/loomcli/darnwiring.go`. Forced by C1 to C3, as docs they would otherwise leave stale.
- **C6** — `contracts/stencils/markers_test.go`: the gated fragment's top-level marker set becomes `nil`. Forced by C3, which moves `measure_call` inside the branch.
- **C7** — `internal/darnengine/spec_test.go`: a new no-tier row plus the `noTierStep` and `noTierDescription` constants, and `noTierStep` added to the gated row's `wantNotInPrompt`. Forced by C3, as the test of the new branch.

**Per decision:**
- **G1:** built by C1 and C3, with C2 and C4 to C7 forced by them.
- **G2:** no change builds it. The Goal marks it optional, and the change description's design decisions give the reason for leaving it out. That is a permitted choice, not a scope finding.

**Findings:** none. Every hunk traces to G1 or is forced by a traced change, and the only point left unbuilt is the optional G2.

Tool calls: none. Throwaway repositories created: none.
