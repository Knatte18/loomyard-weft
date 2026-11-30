```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposed changes that the fixer carried out.

**1. MEDIUM: F4 wording, `docs/overview.md` bootstrap bullet, and the fixer's twin edit near line 1185**
- **Changed text:** "it is an agent strand, on the engine the driver's model-spec resolves to" and "or an agent strand running the loom driver".
- **Problem:** F4's proposal tells the reader that the `llm` driver can run on any engine its model-spec names. It cannot: the driver is Claude-only in effect, so the old "Claude strand" was correct behaviour.
- **Evidence:**
  - `driverSpec` (`internal/loomcli/driverspec.go`) sets `ForkSubagents: true` and `Requires: background-wake`.
  - The only `Supports` method in `internal` is `internal/shuttleengine/claudeengine/capabilities.go:26`.
  - `checkRequirementsAtStart` (`internal/shuttleengine/requires.go`) refuses any engine that does not meet both requirements with `ErrRequirementsUnmet`, so a `codex` driver model-spec is refused before any strand exists.
  - `internal/loomcli/start_driver_test.go` ("a requirements refusal names the driver key and adds no strand") pins that refusal.
- **Case:** set `loom.driver` to a codex model and run `lym loom start`. The doc says a codex agent strand runs the driver, but the start is refused.
- **Possible resolutions:** either dispute F4 (premise false: the engine is resolved but must be Claude), or word it as "resolved from the model-spec, and it must meet fork and background-wake support, which today only the `claude` engine does".
- `start.go:593` help ("a Claude strand running the loom driver") is accurate for the same reason and should stay.

**2. MEDIUM: F2 wording, `internal/loomcli/rownotice_test.go:189` and `internal/loomcli/wiring_test.go:601`**
- **Changed text:** "the landing rows refuse to build without them".
- **Problem:** not every landing row refuses. PR-Review builds with a zero `Env.Landing`.
- **Evidence:**
  - `prReviewEntry` (`internal/shedrecipe/entries_prreview.go`) validates nothing and returns `landingshed.NewPRReview(row.Name, deps), nil`.
  - `NewPRReview` (`internal/landingshed/prreview.go:66`) returns no error.
  - `landingRowDeps` only checks `gate_key`.
  - Only the ParentAlign and Finalize entries reject missing deps.
- **Fix:** write "the ParentAlign and Finalize rows refuse to build without them".

F1, the other F2 edits (`entries_simple_test.go`) and F3: no findings.

Tool calls (5):
- Read `NewPRReview` and grepped the `Env.Landing` users: my context did not show whether PR-Review refuses empty deps.
- Read `driverspec.go` and grepped `ForkSubagents`: my context lacked the driver's launch requirements.
- Read `landingRowDeps` and the three landing row entries: my context lacked their validation.
- Grepped the requirement constants: needed to find which engines declare them.
- Read `requires.go`, the `Supports` implementations, the engine registry and the refusal test: needed to confirm a non-Claude driver is refused.
