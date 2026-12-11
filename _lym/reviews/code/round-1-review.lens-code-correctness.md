```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions and branches the diff adds or changes. I raised one finding: `lym beam autonomy` refuses to run from a task worktree, although its help text says it runs there.

**List: each function or branch, the case I ran, correct or not**

- **`readAutonomy`** (`internal/beamcli/autonomytable.go:62-65`):
  - Run from the prime: `runVerb` hands over the prime's location and the prime's own name. `autonomyWithRefusal` turns that name into an empty slug and reads the prime's chain. Correct.
  - Run from a beam: `ResolveBattenPrime` returns the hub prime's location and `acting` is the beam's name, so the beam's own chain is read. That is the same chain the autonomy module reads for its orch (`dobbyautonomy.go:69`, `worktree.WorktreeName`). Correct.
  - Prime that does not resolve, or a chain that does not read: the view shows `off` with `read:false` and no refusal, and `runVerb` prints Ok. This matches the help text. Correct.
  - A value the key does not take (`configengine.ErrInvalid`): the view shows `off` with `read:false`. `runVerb` prints an error envelope with the view beside it and exits non-zero. The help text says only "prints off with read false". That holds, but the help never says the exit is non-zero. Not a defect.
  - Run from a task worktree: `ResolveBattenPrime` refuses a worktree that is neither the prime nor a beam (`internal/battencli/refusal.go:57-62`). The verb never reaches `readAutonomy`. **Wrong against its help text** (finding 1).
  - Run from a beam that is being landed: `ResolveBattenPrime` refuses it (`refusal.go:68-73`), so that beam's orch cannot read its level. This is shared verb behaviour and matches the beam verbs' existing rules. Noted only.
- **`autonomyTable` and `autonomyTableKeys`**: every key that a row's `keys` names is in the map, including the new `KeyMaxRuns` and `KeyGateHost` (`actions.go:747`). So the panic in `rowNames.name` (`actions.go:495-500`) cannot fire. `KeyAutonomy` now comes from `autonomyName()`, which renders the same string as the old `beamKey(beamsetting.AutonomyKey)`. Correct.
- **`rowNames.cell`**, new switch (`actions.go:810-819`):
  - Setting verdict: renders `setting: &lt;key&gt;`. Correct.
  - Orch verdict on a row with `reports=true`: renders `orch, reports`. Correct.
  - Operator verdict on a row with `reports=true`: renders `operator`. Correct.
  - Orch verdict on a row with `reports=false` (for example `ActionHold`): renders `orch`. Correct.
- **`Decide`** on the new rows, at each level, unread included: `reports` is never read by `Decide`, so the verdicts are exactly the declared cells. The changed rows `ActionCancel`, `ActionQueueMove`, `ActionProjectOrWide`, `ActionSetTriageKeys` and `ActionSetHubWideKey` have no Go caller. `ActionScopeNote` and `ActionReleaseDraft` only gain `reports`, so Go behaviour is unchanged. Correct.
- **`actionOrder`**: it lists all 11 new actions, so `RenderActions` emits each new row once and in a fixed place. Correct.
- **`overviewTableMismatch`** and its test: moved verbatim from `internal/orchengine`. Missing start marker, missing end marker and a block that differs each return a non-empty message, and an equal block returns empty. The mutation check (one `| orch |` replaced by `| held |`) still finds a cell to change, since the table has bare `orch` cells such as the hold row. Correct.

**Findings**

1. **MEDIUM, design.** Location: `internal/beamcli/autonomytable.go:325` (the Long help line "It runs from the prime, a beam or a task worktree.").
   - The verb goes through `runVerb`, which calls `battencli.ResolveBattenPrime`. That function refuses any worktree that is neither the hub prime nor a beam, with "this verb runs from the hub's prime worktree or a beam; %q is neither".
   - So `lym beam autonomy` fails from a task worktree, contrary to its help text. The change description makes the same claim (`_lym/landing/summary.md`, "It runs from the prime, a beam or a task worktree").
   - Evidence: `internal/battencli/refusal.go:57-62`, `internal/beamcli/cli.go:896-925`.
   - Fix: either drop the task-worktree claim from the help text and the description, or give the verb its own resolver that reads the task pair's chain.

Throwaway repositories created: none.

Tool calls:
1. `sed`/`grep` over `internal/hubgeom/autonomy.go:88-130`, `stopclass.rowNames.name` and `internal/battencli/refusal.go:63-80`. My context lacked the refusal tail of `autonomyWithRefusal`, the panic site that `autonomyTableKeys` must satisfy, and the tail of `ResolveBattenPrime` showing which location it returns from a beam.
