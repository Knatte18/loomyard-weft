```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each diff change to the board entry's goal points, and each goal point to the changes that build it.

**Decisions** (the board entry's `## Goal` points; the record has no `Added after Discussion` entries):
- **G1** — the execution-stack section of `docs/overview.md` says shuttle runs Claude and that another engine is no priority.
- **G2** — `lym loom run --help` leaves `Webster` out of the agent rows.
- **G3** — `lym --help` calls `lym` the CLI for a task tracker.
- **G4** — comments in `internal/loomcli` and `internal/shedrecipe` still name a `Publish` row.

**Per change:**
- **C1** — `cmd/lym/main.go:142-143`, the root `Long` text is rewritten. Traces to G3.
- **C2** — `docs/overview.md:2061-2064`, the provider-invariant bullet is rewritten. Traces to G1.
- **C3** — `internal/loomcli/cli.go:381-384`, the `run` `Long` text adds `Webster` and "among them", and changes "all three review segments" to "the review segments". Traces to G2. The review-segment rewording is incidental to presenting the list as examples, so it is no new scope.
- **C4** — four `Publish` comments are rewritten. Traces to G4.
  - `internal/loomcli/roundgate.go:2`
  - `internal/loomcli/wiring.go:660`
  - `internal/loomcli/wiring.go:1295`
  - `internal/shedrecipe/recipe.go:245`
- No change lacks a decision.

**Per decision:**
- G1 — C2.
- G2 — C3.
- G3 — C1.
- G4 — C4, partly. Four comments that still describe a `Publish` row or `NewPublish` as existing are left unchanged; see finding 1.

**Findings:**

1. **MEDIUM**, class `scope`, location `internal/shedrecipe/entries_simple_test.go`.
   Goal point G4 is only partly built: four comments in the two named packages still describe a `Publish` row or `landingshed.NewPublish` as existing.
   Evidence:
   - `internal/loomcli/rownotice_test.go:189`: "the Publish and Finalize rows refuse to build without them".
   - `internal/loomcli/wiring_test.go:601`: the same sentence.
   - `internal/shedrecipe/entries_simple_test.go:27`: "which legally satisfies NewPublish/NewFinalize -- both construct their resolver…".
   - `internal/shedrecipe/entries_simple_test.go:169`: "Publish and Finalize override it because newTestEnv(t) leaves Env.Landing zero".

   `internal/shedrecipe/registry.go` and `internal/landingshed` have no `Publish` row or `NewPublish` constructor (`grep` for `^func New` in `landingshed` lists only `NewDescriptionGate`, `NewPRReview`, `NewParentAlign` and `NewFinalize`).
   The `Publish` strings in `reviewstatus_test.go`, `checklist_test.go`, `looplock_test.go` and `landingdeps_test.go:346-454` are test data that use `Publish` as an arbitrary row name, so they are not findings.
   Fix: rewrite the four comments to name the landing rows that exist, `ParentAlign` and `Finalize`, or the landing rows in general:
   - in `entries_simple_test.go:27`, "NewParentAlign/NewFinalize";
   - in `entries_simple_test.go:169`, "ParentAlign and Finalize";
   - in the two loomcli test comments, "the landing rows refuse to build without them".

Outside my lens, one note: `docs/overview.md:2075`, in the execution-stack section, still says "a Claude strand" for the `llm` driver. `loomengine.ResolveDriver` resolves that driver through the model-spec registry. The affected-set lens and the handler own this.

Tool calls: none. My inherited context already held every file and line cited.
