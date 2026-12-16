```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens over the decision record. I checked pairs of decisions, then criteria and constraints against the decisions they touch.

**Pairs checked**
- D1×D2, caller and admission on the two sides of the tent: held. D1 states the weaker caller source.
- D1×D3, table and help output: held.
- D1×D7, the same runner outside a tent: held. The caller's process takes the daemon's role, and the detached driver still outlives it.
- D2×D3, the argv rule against rows that run in the slug's worktree: **broken** (finding 1).
- D2×D3, slug admitted against fabric's list before `NamedWorktree`: held.
- D2×D6, the `records` path as caller text: held.
- D2×D7, stopped daemon or lost exchange: held. The client never resends after a write.
- D2×D7, two 8 MiB outputs on creel's answer line: held for ordinary text, since the client takes 64 MiB (`internal/creelengine/client.go:28`).
- D3×D4, config flags, the layer, the payload as module name: held.
- D3×D5, every write row gated, including `loom resume` and `drift defer`: held.
- D3×D7, `drift defer`'s permit against the strand name the runner sets: held.
- D3×D7, `loom resume`, the detached driver and its later hand-over: held. The hand-over uses the same `spawnDetachedDrive`.
- D3×D7, `loom resume` without `--no-wait` against the keep-warm cap: held. The lost exchange names a read, and the child runs on.
- D4×D5, `shuttle.tenting` from off to on, on to off, and to the planned `shim`: held.
- D4×D7, `creel` and `env` writes against the child's own guard: held.
- D5×D7, tenting read on the host, with `LYM_TENTED` stripped as a `LYM_` variable: held.
- D6×D7, an in-process read under the output cap: held.
- D6 against itself, `os.Root` at `.lym/` against the subdirectory list: **broken** (finding 2).

**Criteria and constraints**
- Tier 0 admission rows against D1 to D6: held, but no row pins the argv of a worktree row (finding 1).
- `TestDecide` rows against D2: held.
- Tier 2 smoke against D1, D2, D3, D6 and D7: held. The second hub needs tenting on for its writes, which follows from D5.
- `PATTERN-strand-broker`'s declared text against D2: held.
- The `run_settings`, `hubWriteRefusal`, n/a and agent policy facts against D3, D4, D5 and D2: held.
- The plan-writer note against the import graph: held. `internal/configreg` and `internal/shuttleengine` import none of `sandboxhub`, `strandbroker` or the CLI packages I searched for.

**Findings**

1. **BLOCKING, design, `_lym/discussion/decision-record.md`, D2's Bound (argv sentence) against D3's and D7's worktree rows.**
   - **Summary:** D2 says the argv ends with `--` and "every caller positional, the slug and the payload". For `loom status`, `drift status` and `loom resume`, the slug only picks the directory the child runs in. Built as D2 says, all three rows fail:
     - `lym loom resume -- <slug>` and `lym drift status -- <slug>` are refused by `cobra.NoArgs`.
     - `lym loom status -- <slug>` takes the slug as a run id, and its help says status refuses when no seed exists at that id.
   - **Effect:** Resuming a run and reading its status, which the board entry asks for, would not work. No criterion would catch it, because the smoke test drives none of the three rows.
   - **Fix:** In D2, say the slug goes into the argv only for a row whose verb takes one (`tender pause`, `resume`, `revive` and `drift defer`), and otherwise only selects the worktree. Add the built argv of one worktree row, such as `loom resume`, to the tier 0 criterion.
   - **Evidence:** `internal/loomcli/resume.go`, `resumeCmd` (`Args: cobra.NoArgs`). `internal/driftcli/cli.go`, `statusCmd` (`Args: cobra.NoArgs`). `internal/loomcli/cli.go:449` (`status [<run-id>]`) and `:340` (`runID = args[0]`).

2. **MEDIUM, design, `_lym/discussion/decision-record.md`, D6's mechanism paragraph against its Bound.**
   - **Summary:** The Bound allows only `logs/`, `loom/` and `shed/` under `.lym/`, but the root is opened at `.lym/` itself. `os.Root` refuses only what leaves the root, so it follows `.lym/logs/../reed.json`, or a relative link in `.lym/logs/` to `../shuttle/<run>/login-held.json`. The record does not say the subdirectory rule is judged on the resolved path.
   - **Reach:** The sandbox's own agents can write such a link, since the policy grants a session write access to its records worktree.
   - **Fix:** Open one `os.Root` at each of `logs/`, `loom/` and `shed/` instead of one at `.lym/`.
   - **Evidence:** `go doc os.Root` ("Methods on Root will follow symbolic links, but symbolic links may not reference a location outside the root"). `internal/tenting/agentpolicy/grants.yaml`, the `records` grant (read, write).

**Tool calls**
- A grep and `go list` for `beam status`, the tent mark's name, creel's line limits and import cycles. My context lacked all four.
- A read of `internal/shedverbs`' status files and a grep for positional handling, to see what `loom status` does with an argument. My context had only its help text.

I created no throwaway repository.
