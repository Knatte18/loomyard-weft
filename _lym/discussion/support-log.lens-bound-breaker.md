```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked the decision record's claims, bounds and guarantees.

**Findings**

1. **BLOCKING — Constraints, D9: a run never waits for the reset.**
   - The record claims a fixed account "waits for the account's reset through the existing wait" once `SwitchAccountOnLimit` reports false. That holds only for the orch watcher, not for a task run.
   - In a run, `internal/shuttleengine/accountrelaunch.go` `switchAccountAtLimit` handles a false switch "as it is without a switch". `internal/shuttleengine/apierrorretry.go` `retryAPIError` then re-sends the usage-limited turn end like any API error, with exponential backoff, up to the spec's `APIErrorRetries`. After that the run ends through `classifyDeadlineExpiry` with `OutcomeAPIError`.
   - Counterexample: a task on `account: 1` hits its five-hour limit with 3 h left. Its retries run out long before the reset, and the run ends as an API error. It does not wait.
   - The operator's rule says "the run waits for the account's reset". The design needs a real wait until `ResetsAt` for a fixed account, or must name what turns the ended run into a resumable halt.

2. **MEDIUM — D5, D6, D10: the launch cannot reach D2's lookup by import.**
   - D5's fill at the next launch and D6's per-launch resolution have the Claude launch resolve `beam.account` "through D2's lookup".
   - `go list -deps ./internal/hubgeom` lists `internal/shuttleengine/claudeengine`. So hubgeom already depends on claudeengine, and claudeengine cannot import `hubgeom` without an import cycle.
   - The record names no seam for handing the resolved value or a resolver into the launch. The mechanism as written cannot be built, and the plan has to invent the seam.

3. **MEDIUM — D3: a task worktree's own `beam.account` is dead or wiped.**
   - D3 says a task's worktree files may set `beam.account` through `--layer local` and "then win for that task's next resolution". But D5 resolves a task only once, at creation, or when its row is missing. No next resolution reads that local value.
   - `PATTERN-config-layers` also says Seed-Child rewrites the pair's local layer to equal the task's `run_settings`, and those never hold `beam.account` (D1). Any local `account` is erased at Seed-Child.
   - Either drop this claim or say which resolution reads it.

4. **MEDIUM — D1, D2: a beam's stored values are ignored, and a done beam is ambiguous.**
   - D1 refuses `account` on a beam project only at write time. A plain project that already holds `account` or `run_settings` can later become a beam through the beam verbs, which alone set the flag. D2 then never reads those entry values ("a task or plain project then reads its entry"). Its members silently lose an inherited `account: 2`, which matters for the data-binding rule.
   - D2 also says "a done project still counts as a place and reads its entry". It does not say whether a done beam, ended by `EndBeam` and possibly still holding its worktree, is read from its worktree or its entry.
   - The record needs a rule for both: the beam conversion, and a done beam.

5. **MEDIUM — D4: the old shape's way forward is unproven.**
   - D4 promises the refusal names `lym config claude --layer machine --unset &lt;key&gt;`. But `configengine.ValidateMachine`'s shape and retired-key refusals say only "remove it from the machine override". So claudeengine needs its own message.
   - The record also does not establish that `lym config claude --layer machine --unset` can run while the machine file fails its own load. If the verb loads, and so validates, the file first, the named way forward may itself be refused.

6. **LOW — D5: the row shape breaks older builds.**
   - The account file's known `worktrees` key changes from name→string to a row holding a value and an account.
   - An older binary on the same machine, during a rollback or an unrebuilt pinned lym, fails to decode the object where it expects a string, and its launches fail. `PATTERN-tolerant-records` tolerates unknown keys, not a type change of a known one.
   - Storing the rows under a new key avoids this.

7. **LOW — D9: "No other path changes a fixed row" is false as worded.**
   - D6 rewrites a fixed prime or beam row at each launch, and D10's `set` rewrites a task row.
   - The bound should name those two operator-driven paths as the only exceptions.

8. **LOW — D7, D13: `RecordStatusLine` refuses unlisted names.**
   - Today it refuses any name `claude.accounts` does not list.
   - D7 runs the status line on every account, `default` and fixed unlisted numbers included. D4's map lists only the `auto` pool, so `default` and unlisted fixed numbers are still refused.
   - The record should say that the refusal changes to accept `default` and any number.

9. **LOW — D1: promote goes around the caller check.**
   - `lym board promote --account` does not run through `prepareRunSettings`. D1's caller check (`refuseRunSettingsCaller`) needs to cover promote as well as upsert.

**Claims attacked**

| Claim | Result |
|---|---|
| A fixed account waits through the existing path (Constraints, D9) | Broken (1) |
| A launch resolves through D2 (D5, D6) | Broken (2) |
| A task's local `beam.account` wins (D3) | Broken (3) |
| A beam project refuses `account` (D1) | Broken on conversion (4) |
| A done project reads its entry (D2) | Ambiguous for a beam (4) |
| The old shape is refused with an `--unset` way forward (D4) | Unproven (5) |
| An old row's naming reads as no row (D5, tolerant records) | Held for this build, broken for older builds (6) |
| No other path changes a fixed row (D9) | Broken as worded (7) |
| The status line runs on every account (D7) | Gap (8) |
| The caller check covers `account` changes (D1) | Gap for promote (9) |
| A `default` launch unsets the variable despite `env.vars` (D7) | Held: the unset is chained innermost |
| A chain loop ends at P0 (D2) | Held |
| A slug the board lacks falls back to `ParentOf` (D2) | Held |
| One board read per chain (Constraints) | Held |
| An `auto` row keeps its account at an orch launch after a switch (D6, D9) | Held |
| The README stays machine-independent (D11) | Held |

**Tool calls**

- `go list -deps ./internal/hubgeom` with a grep for `internal/hubgeom` imports under `internal/shuttleengine`: my context did not show whether claudeengine can import hubgeom.
- `configcli` machine-layer grep plus the `switchAccountAtLimit` span of `internal/shuttleengine/accountrelaunch.go`: my context lacked the in-run handling when no switch happens.
- `internal/shuttleengine/apierrorretry.go`'s `retryAPIError` doc: needed to tell whether that handling waits for the reset or retries and ends the run.
