```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the board entry's Goal points and checked that each Goal point is built.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- **G1:** give `lym shuttle run` a repeatable `--skill` flag, as on `lym shuttle open`, that sets the run spec's `Skills`.
- **G2:** run the check lym runs for its own roles, that each preloaded skill was loaded.

**Changes and what they trace to**
- **C1:** the `skills` variable, the `--skill` StringArrayVar and `Skills: skills` in the Spec (`internal/shuttlecli/run.go` diff lines 75, 111, 119). Traces to **G1**.
- **C2:** the `SkillsInOrder` row, the `wantSkills` field, the `Spec.Skills` assertion and the doc-comment lines in `TestRunCmd_FocusFlag` (`internal/shuttlecli/cli_test.go`). Forced by C1, as its test.
- **C3:** the `--skill` paragraph in `docs/overview.md` at line 1005. Forced by C1, since that doc lists the `lym shuttle run` flags.
- **C4:** the new paragraph in the `run` Long help, "Each --skill, repeatable, …" (`internal/shuttlecli/run.go` diff lines 91–93). Forced by C1, as its help text.
- **C5:** cuts to the Long help: the hidden-anchor reason and the died/api-error paragraph. Both statements move into the `internal/shuttlecli/cli.go` header (diff lines 12–14). Forced by C4: commit 3b19d807 keeps the Long help under `maxLongBytes` in `cmd/lym/clitree_test.go:169`, which C4's added text would push past. Each statement is moved, not dropped, so it is not unrequested scope.
- **C6:** the `--skill` lines in the `cli.go` header (diff lines 9–11). Forced by C1, as documentation of the new flag.

**Each decision and the changes that build it**
- **G1:** built by C1, with C2–C4 and C6 forced alongside it.
- **G2:** built by C1 routing the CLI's `Spec.Skills` into `Runner.Run` → `start` → `loadSkillsThenPrompt` (`internal/shuttleengine/run.go:640-649`, `:892-918`).
  - Every role start sets `ConfigRole` on the same `Spec` and takes the same path: `sheddriver/tacklerprompt.go:125`, `gatefixer/spawn.go:130`, `websterengine/runlevel.go:739` and others.
  - Along that path, `start` refuses an engine without `SkillLoader`, and `settleLoadTurn` (`run.go:1111`) asks once more for each missing skill, then skips it with a warning.
  - The brokered path carries the whole spec through `r.broker.Start(normalized)` (`brokered.go:354`).
  - So a hand-started run gets the same check, and no further change is needed.

**Findings:** none.

Tool calls:
1. Grepped for the `ConfigRole` start sites and read the head of `settleLoadTurn`, to confirm that lym's own roles get their skill check on the same path. My context did not hold those callers.

No throwaway repository created.
