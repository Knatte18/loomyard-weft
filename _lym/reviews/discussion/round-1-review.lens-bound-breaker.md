```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I tested each claim and bound in the record and tried to break it.

**Claims attacked**
1. D4, "`configengine.Unset` rewrites the file with no load or validation": **held** (`internal/configengine/set.go:125-147`).
2. D4, the way forward `lym config claude --layer machine --unset accounts account_pins` clears the refused file: **broken**.
3. D4, the claude engine's own load check names `--unset`: **held as new work**. Today `loadConfigOrRefuse` wraps every load error with a `--layer <default|worktree|local>` way forward (`claudeengine.go:103`), so this message is new code, not existing behaviour.
4. D9, "the wait lasts until the reset the limit states, which a status-line reading caps at the window's length, seven days at most": **broken**.
5. D9, "the run's deadline does not end it during the wait; a stop or pause still ends it": **held** as stated, but its upper bound is the broken claim 4.
6. D9, a missing row waits and an old session's switch never moves it: **held**. `SwitchAccount` already returns false when nothing is recorded (`accountswitch.go:44-47`).
7. D9, "a fixed row changes only through two operator-driven paths: D6 and D10": **broken**.
8. D10, the strand-slug refusal means "no run's agent moves a worktree off its account": **broken**.
9. D1, `promote` and `upsert` pass `refuseRunSettingsCaller`: **held**, with the same env-var weakness as claim 8 (`runsettings.go:24-25,94-97`).
10. D5, the darwin login check is the directory's existence since the login lives in the keychain: **held**. The keychain fact is pinned by `accountpick_test.go:180`, where `loggedIn("darwin", …)` is true with no credentials file.
11. D5, "the old `worktrees` map is left as it is, so an older build still reads its own entries": **broken in effect**.
12. D8, with every candidate passed over, the pick takes "the one whose latest block ends first": **held**, reading "block" as `blockingResets`, which already counts over-threshold window resets (`accountpick.go:30-48`).
13. D2, a loop among project links ends the walk at P0: **held**. Today's walk already ends a cycle at the prime (`hubgeom/tasksetting.go:26`).

**Findings**

- **BLOCKING · design · `decision-record.md` D4 (the `--unset` way forward)**
  The single named way forward fails on the most common old file: one that holds `claude.accounts` but no `claude.account_pins`.
  - `configengine.Unset` → `yamlengine.RemoveKeys` returns "no key account_pins in the file" and writes nothing.
  - The operator is left with a machine file that refuses every Claude launch, the orch on neve included.
  - Evidence: `internal/yamlengine/layers.go:469-475`, and the `Unset` doc at `internal/configengine/set.go:124` ("a key the file does not hold is an error … nothing is written").
  - Fix: name only the keys the file holds, or one `--unset` per key.
  - D4's acceptance criterion needs a case with `accounts` alone.

- **MEDIUM · design · `decision-record.md` D9 (Bound sentence)**
  The stated upper bound on the wait is false. The reset a limit states is parsed from the turn-end text by `usageLimitResetsAt`, which has no window cap. Only `parseStatusLine`'s readings are capped.
  - Counterexample: a limit message reading "resets Jan 1, 2am (Europe/Oslo)" written on Jan 2 resolves to next year, so the run waits about 364 days.
  - Evidence: `internal/shuttleengine/claudeengine/usagelimit.go:63-65` (year+1 branch), the call at `accountswitch.go:50`, and the cap applying only at `accountverbs.go:223`.
  - Fix: D9 caps the wait itself, for example at the longest window's length from the time the limit was read. The D9 `shuttleengine` criterion should pin that cap.

- **MEDIUM · design · `decision-record.md` D10 (strand-slug refusal)**
  The guard reads `LYM_STRAND_NAME`, an env var reed injects into the agent's own shell.
  - Counterexample: an agent in a task pane runs `env -u LYM_STRAND_NAME lym claude account set 2` (or `LYM_STRAND_NAME= lym …`), parses as an operator with no slug, and moves its fixed worktree to account 2.
  - The existing check it copies says outright that it "guards a mistaken write, not a determined one" (`internal/boardcli/runsettings.go:24-25`). The env key is defined at `internal/agentname/agentname.go:59-60`.
  - The record's "so no run's agent moves a worktree off its account" overstates the guard against the operator's hard rule, and states no bound.
  - Fix: state the bound (mistaken use only), or tie the refusal to something an agent cannot unset.

- **LOW · design · `decision-record.md` D9 ("only through two operator-driven paths")**
  D6's path is driven by whoever writes `beam.account` in a beam's `beam.yaml`. D1 itself names `lym config beam --set account=<value>` in the beam's worktree as the way to do that, so a beam's orch, an agent, can rewrite every fixed row under that beam.
  - The new board-side caller check also lets a beam's orch set `account` on entries under its beam (`runsettings.go:97-99`).
  - The fixed row is still moved only by deliberate config changes, so the hard rule holds. "Operator-driven" is the wrong bound: it should name the operator, the hub orch and a beam's orch within its beam.

- **LOW · design · `decision-record.md` D5 ("so an older build still reads its own entries")**
  An older build running beside the new one cannot load the machine file in the new map shape.
  - `ValidateMachine` refuses a shape that differs from its template, so the old build refuses every launch, whatever `worktrees` holds.
  - Evidence: `internal/configengine/layers.go:367-369`.
  - The coexistence claim holds for the account file only. The record should say so, or drop the claim.

**Tool calls**
1. `usagelimit.go:60-80`, `orchengine/restart.go:30-70` and the `StrandNameEnv` definition and users: needed for the month/year reset branch, the orch's switch path and where the strand name comes from, which the manifest showed only in part.
2. `git diff` of the decision record: the file changed on disk mid-review, so I checked what changed.
3. `grep` of the record's Added-after entries: confirmed the current entries; the second one, about the status line, is new since the manifest.
