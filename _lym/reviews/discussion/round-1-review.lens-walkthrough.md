```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision on one concrete case, step by step, and checked the end state against the decision's purpose.

**Decision walk list**
- D1, purpose met: the operator runs `upsert` with `account: "2"` on a note, then `promote`. The note keeps its value, `refuseRunSettingsCaller` lets a caller with no slug through, and a beam project is refused.
- D2, purpose met for a plain project: task T sits under plain project PP, which sets `run_settings` `beam.autonomy=full`, under beam B, under P0. PP's value reaches T.
- D2 with `beam.account`, purpose missed: task T sits under beam B, B sets `beam.account: 1`, and B's worktree is not on T's machine. B is passed over and T resolves P0's value (finding 5).
- D3, purpose met: the prime's `beam.yaml` sets `beam.account: 1`. `checkTaskSetting` turns that into "1", and a task under P0 with no entry value resolves it.
- D4, purpose missed: the machine file holds the old `accounts` list and no `account_pins`. The launch is refused, the operator runs the named `--unset accounts account_pins`, and `RemoveKeys` refuses the missing key, so nothing is written (finding 1).
- D5, purpose met: P0 is set to `1` and batten makes task T. T resolves "1", the login check passes, the row `{1, 1}` is written, and the launch exports `~/.claude-account1`.
- D5 with the added entry, purpose missed: the hub registers only `1` and an entry names `2`. D1 stores it, D5 resolves it, the directory holds a login, and the run starts under account 2 (finding 4).
- D6, purpose met: the prime's value changes from `1` to `2` and the next orch launch rewrites the row. For an `auto` prime whose row already says `auto`, the account is kept.
- D7, purpose met: a `default` launch with `env.vars` `CLAUDE_CONFIG_DIR=/x` unsets the variable and records "default". The status-line command is built from `launched.Account` (`claudeengine.go:281`, `settings.go:266`), so a number reaches `statusline`.
- D8, purpose met: account 2 at five-hour 85% and seven-day 5% has use 85; account 1 with only seven-day 40% has use 40, so account 1 is picked.
- D9 on the held turn path, purpose met only in part: a fixed row hits a limit whose text says "resets Oct 30, 2pm (Europe/Oslo)" and is read on Oct 31. The wait's input is the parsed reset, a year away and not capped (finding 2).
- D9 on the load-turn path, purpose missed: a fixed account is limited during the skill-load turn. The switch reports false, and the turn end is counted as an API error, with no wait (finding 3).
- D10, purpose met except for the hub orch's way forward: the operator, from a shell with no strand name in the task worktree, runs `set 2` and the row is written. The hub orch, whose working directory is the prime, is refused (finding 6).
- D11, purpose met: T under PP, where PP holds `auto`. The README shows T's own empty value, and `--text` shows `auto`, marked as inherited, with the account its row holds.
- D12, purpose met: it is a docs-only decision.
- D13, purpose met: account 2 with both windows prints `account2: [5h: 1%] [7d: 0%]`.

**Findings**

1. BLOCKING, design, decision-record.md D4: the refusal's single way forward fails on the common old shape.
   - Case: a machine file holding the old `accounts` list but no `account_pins`.
   - `lym config claude --layer machine --unset accounts account_pins` stops because `RemoveKeys` refuses any missing key and nothing is written, so the launch stays refused.
   - The D4 criterion pins only that the message names the command, not that the command clears the file.
   - Evidence: `internal/yamlengine/layers.go:469-475` and the `Unset` doc at `internal/configengine/set.go:120-125` ("a key the file does not hold is an error … nothing is written").

2. MEDIUM, design, decision-record.md D9 "Bound:" line: the wait never sees the status-line cap.
   - The wait runs to `UsageLimit.ResetsAt`, which `usageLimitResetsAt` parses from the limit's own text.
   - A clause with a month and day resolves to "that date, in the timestamp's year or the next", so the wait can last up to a year.
   - The cap at the window's length lives only in `parseStatusLine`, which handles status-line readings and is never applied to this reset.
   - Evidence: `internal/shuttleengine/claudeengine/accountswitch.go:50`, `usagelimit.go:20-60`, `accountverbs.go:223`.

3. MEDIUM, design, decision-record.md D9: a fixed account limited during the skill-load turn is not held.
   - The wait is specified only on the held turn-end path.
   - On the load-turn path, an unswitched limit goes to `watch.apiErrorRead` and is counted as an API error.
   - So a fixed-account run that starts while its account is limited fails the start instead of waiting. No criterion covers the start path.
   - Evidence: `internal/shuttleengine/loadturn.go:251-283` and `accountrelaunch.go:33-56` (`switchAtLoadLimit`: "A failed switch … the load hold counts the turn end").

4. BLOCKING, design, decision-record.md D1, D4, D5, D7, D10 against "Added after Discussion: Accounts are registered per hub": an unregistered number still runs.
   - D4 says "A fixed number needs no listing".
   - D1 stores any positive integer, D5 checks only the directory and its login, D10's `set` checks only the directory, and D7 records status-line readings "listed or not".
   - Case: the hub registers `1`, an entry names `2`, and the run starts under account 2. The added entry rules that this never happens.
   - Evidence: decision-record.md D4 line "A fixed number needs no listing", D5 and D10. `MachineFile(board, module)` (`internal/configengine/layers.go:123`) shows the machine layer is already per hub, so the fix fits D4's key.

5. MEDIUM, design, decision-record.md D2's beam bullet: a beam absent on this machine is passed over even for `beam.account`.
   - A task under a beam bound to `1` then silently resolves its ancestor's value, such as P0's `auto` or `2`.
   - That breaks the entry's hard rule that a project's data must not reach any other account. The D2 criterion pins the pass-over as intended.
   - Evidence: decision-record.md D2 ("is passed over otherwise"), `internal/hubgeom/tasksetting.go:20` ("left out, so its parent's value applies"), and the board entry's "A fixed account never changes" section.

6. LOW, design, decision-record.md D10: the hub orch way forward has no stated route.
   - The refusal names the hub orch as the way forward, but `SetAccount` writes the row of the worktree the engine is told about, which is the working directory's.
   - The hub orch's working directory is the prime, where `set` is refused.
   - D10 states no way for the hub orch to name the task worktree, such as running the verb from that worktree.
   - Evidence: `internal/shuttleengine/claudeengine/accountverbs.go:68-80` (`worktree := c.worktree`).

The decision record changed on disk during this review. These findings are against the version in my inherited context.

Tool calls:
1. Read `claudecli/cli.go` and the status-line command source, to learn how the status line gets its account; the manifest lacked the CLI.
2. Grepped `switchAtLoadLimit` and the start of `loadturn.go`, to trace D9's load-turn path, which is one hop past the manifest.
3. Grepped `askedLimit` and the status-line installers, to find where the load hold acts on a limit and where the status-line command is written.
4. Read `settings.go` `statusLineCommand` and `loadturn.go` `readLoadTurn`, to confirm the account the status line gets and how an unswitched load-turn limit is handled.
