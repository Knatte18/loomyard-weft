```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already read or write each piece of state the record changes. Three MEDIUM findings and two LOW.

**Findings**

1. **MEDIUM — D5, D6, D8 (where the launch-time resolution runs).** `claudeengine.Claude.resolveLaunchAccount` is the one resolver, and it has three callers:
   - every launch: `command.go` and `claudeengine.go`
   - `resumeConfigDir` and `CarryTranscript` in `resume.go`
   - `resolvedConfigDir` in `transcriptread.go`, a read-only path that logs and degrades on error

   D5 fills a missing row, D6 rewrites a prime or beam row, and D8 picks for `auto`. All three write rows "at launch". If they run inside that resolver, a transcript read or a resume probe writes rows and runs picks. A missing account directory would then make transcript reads fail, where today they degrade.

   The launch path also knows only the worktree's name, kind and `AccountDir`. It has no board and no chain, and the record does not say how the D2 lookup reaches the Claude engine.
   - Fix: state that only a launch writes or picks, and that resume and transcript reads only read the row.
   - Fix: name who resolves the value and hands it to the engine. The caller side would keep `PATTERN-shuttle-provider-seam` intact.

2. **MEDIUM — D4, D7 (the config directories lym knows).** `knownConfigDirs` in `transcriptread.go` builds its list from `claude.Accounts[].ConfigDir` plus `env.vars` `CLAUDE_CONFIG_DIR`. `CarryTranscript` and `newestTranscript` search those directories.
   - D4 drops `config_dir` and lists only the numbers in `auto`'s pool, so `~/.claude-account&lt;n&gt;` for an unlisted fixed number is unknown.
   - D7 drops `env.vars` `CLAUDE_CONFIG_DIR`.
   - The result: a transcript under an unlisted number, or under `~/.claude`, is never found for a resume or a read of a session that is no longer live.
   - Fix: the known directories are `~/.claude` plus every `~/.claude-account&lt;n&gt;` present on disk, or at least every number a row names.

3. **MEDIUM — D7, D13 (status line for unlisted accounts).** `RecordStatusLine` refuses an account name that `claude.accounts` does not list. `readUsage(dir, claude.Accounts)` reads usage only for listed accounts. `statusLineCommand` is documented as "on the listed account".
   - D7 runs the status line on every account, `default` and unlisted fixed numbers included. That breaks unless the refusal goes, and D13's test case `default: [5h: 3%]` would hit the refusal.
   - The record says nothing about removing the refusal.
   - Fix: say that `lym claude statusline` takes `default` or any positive number and records it. `auto`'s reads still use only listed numbers.

4. **LOW — D1 (board replay).** `boardengine/replay.go` merges fields through a field table with one row per field, and `profile` is one of them. If `account` gets no row, the replay merge of a concurrent board write can drop it.
   - The record's "known key of the tolerant entry record" covers older builds, not the replay merge.
   - Fix: one clause saying `account` joins the replay field table.

5. **LOW — D3 (a task's local `beam.account`).** Seed-Child rewrites a task pair's local layer to equal the entry's `run_settings`, per `PATTERN-config-layers`. D1 makes `run_settings` refuse `beam.account`, so Seed-Child wipes any `beam.account` the task's local file sets. D5 also resolves at Worktree-Create, before Seed-Child has run.
   - So D3's sentence that a task's worktree files may set `beam.account` and win reaches only a later fill at launch, and Seed-Child undoes it on the next run.
   - Fix: drop that sentence, or say the local file is not a durable place for `account`.

**Paths that survive**

- **D2:**
  - `hubreconcile`'s `carryMovedRunSettings` and `boardengine.RewriteRunSettings` walk every entry's `run_settings`. Plain projects carrying `run_settings` are handled.
  - The hubreconcile walk that moves default-layer keys to the prime covers `beam.account` once it is a per-task key.
  - `hubgeom.BeamModes` and `hubgeom.Autonomy`, with their callers in orchcli, slackcli and arbiterstop, all build the chain through the one builder.
- **D5:** `adoptcli/foreground.go` calls `deps.PickAccount` twice, and the record covers adopt. The `keepEntry` flag at battencli's two call sites, which keeps an existing row when a pair is rebuilt, has no counterpart in D5's "write the row". For a fixed value this is harmless. For `auto`, D5 should say an existing `auto` row is kept. LOW, folded into this item.
- **D9:**
  - The orch watcher's `restartOnTurnEnd` keeps its usage-limit wait when the switch reports false.
  - `shuttleengine/accountrelaunch.go` handles the limit as it would without a switch.
  - An `auto` prime relaunched through Resume keeps the switched account, because D6 keeps the account of an `auto` row.
- **D6 and D10 resume:** `CarryTranscript` copies the transcript into the newly resolved directory.

   Note for the D9 hard rule: when the operator changes a fixed value through D6 or `lym claude account set`, the next resume copies that project's transcript from the old account's directory into the new one. That is operator-driven, but the record does not say so.

**Tool calls**

- Grepped the `resolveLaunchAccount`, `readUsage`, `statusLineCommand`, `PickAccount` and transcript-copy call sites, because my context lacked every reader of the account state outside the files already read.
- Read the account resolution in `resume.go`, `transcriptread.go`, `claudeengine.go` and `settings.go`, because my context lacked how resume and transcript reads use the resolver.
- Read `knownConfigDirs`, the `profile` row of `replay.go` and the `run_settings` walk in `hubreconcile`, because my context lacked how the directory list, the replay merge and the reconcile walk treat the changed state.
