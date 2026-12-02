```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked the record's bounds, guarantees and claims about existing code, looking for a concrete counterexample to each.

**Claims attacked**
- D1, the walk adding a letter it writes to the hub's list "in the same commit": broken (B1).
- D1, keeping the unset for a directory that resolves to `~/.claude`: held (accountenv.go:22-25).
- D2, the one-time seed from the account directories keeping every machine working: broken, because it drops the registrations that exist today (B2).
- D2, unregistering while sessions still run on that number: broken; the status line's behaviour is not stated (B8).
- D3, the positional default needing no machine-file write: held.
- D4, `lym claude run` never taking a print flag: broken, because the words after `--` pass through unbounded (B7).
- D5, the removal of gone hub launchers matching only hub launchers: held (`Shortnames` matches only the `lym-hub-` prefix, desktoplauncher.go:101).
- D6, a per-hub block still ahead reading as a block across every hub: held.
- D7, the status line running on each `refreshInterval` tick: held. Claude Code 2.1.334's schema defines `statusLine.refreshInterval` in seconds, minimum 1: "Re-run the status line command every N seconds in addition to event-driven". It also re-runs at a window's `rate_limits` `resets_at`.
- D7, the payload carrying `transcript_path`: held (the string is in the binary).
- D8, the bound on rate_span: broken from below, since only an upper bound is stated (B5).
- D8, the floor of one point over the active time: held.
- D9, the pin marker as a durable operator pin over the chain: broken, because it lives only in a never-tracked cache (B4).
- D10, admission and reservation in one hold of the ledger lock across hubs: held.
- D10, a started launch removing its reservation well within the lapse: holds for the reservation itself, but the hold is not handed on to the launch (B6).
- D10, reservations not crossing machines: held, and stated.
- D11, task_account at a beam that is absent from this machine: held. The per-place lookup reaches that beam's account, and that lookup stops at an absent beam (tasksetting.go:193-198).
- D12 and D13, the relaunch from a live, already-watched orch: broken, because the watcher can be lost (B3).
- D13, the detached child outliving the calling session: held, since it is started as orchcli starts its detached watcher.
- PATTERN-daemon-wakeups, no new wait loop: held, since tasks are re-checked on dobby's own pass.

**Findings**

**B1 — MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md:39-41` (D1).
- Summary: "a letter it writes that the hub's letter list lacks is added to that list in the same commit" cannot hold for a beam.yaml rename.
- The walk commits each worktree's beam.yaml rename in that worktree's own reconcile commit, while claude.account_letters sits in the hub's tracked default claude config in the Bolt checkout.
- Counterexample: the prime's beam.yaml holds `2` and the hub's list is `[A]`. The hub-wide step is skipped on a walk (`reconcileHubWide` returns skipped, for example on a merge in progress), but `reconcileWorktree` still writes `B`. D3 then refuses `B` as a letter written as a letter that the list lacks, so every launch there, the orch's included, is refused until a later walk adds `B`.
- Fix: state the order. The hub's list is committed before any worktree or entry rename that writes the new letter, and a worktree rename is held while that list commit has not landed.
- Evidence: internal/hubreconcile/walk.go:246 and :346; the `RenameWorktreeValues` call at :406; decision-record.md:72.

**B2 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md:56-58` (D2).
- Summary: the one-time seed registers every `~/.claude-account&lt;n&gt;` directory present and ignores today's registrations, so an account the operator left unregistered becomes an `auto` candidate.
- Today the hub's claude.registered_accounts is the only registration (accountconfig.go:78). D2 retires that key to "absent" and migrates only the older `accounts` list.
- Counterexample: `~/.claude-account3` holds a login the operator kept out of claude.registered_accounts. After the upgrade it is registered, and D9 starts sessions on it.
- Fix: seed from the union of the machine's hubs' claude.registered_accounts where any hub sets the key, and fall back to the directories only when none does.
- Evidence: accountconfig.go:78-89; decision-record.md:58.

**B3 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md:219-221` (D12) and `:233-235` (D13).
- Summary: relaunching an orch found alive, while its watcher is live, can leave the relaunched orch with no watcher. The record does not say how the watcher is stopped or started again.
- D12 acts in beam-up's already-running branch, where `DecideStart` returns `StartAlreadyRunning` because the strand and the watcher are both live. That branch spawns no watcher. Only `StartRelaunch` follows `relaunchStrand` with `spawnWatcher`.
- `relaunchStrand` removes the strand, then launches, then saves the state onto the new strand. A watcher tick inside that window reads its state's strand as dead, records "strand gone" and exits. The same holds for D13's detached child.
- Fix: in D12, and in D13 by reference, state that the relaunch stops the live watcher first and spawns a watcher on the new strand, as `StartRelaunch` does. Add a tier1 assertion that a watcher holds the watch lock after the relaunch.
- Evidence: internal/orchengine/watcher.go:276-285; internal/orchengine/launch.go:30-38; internal/orchcli/start.go:684-707 and :761-800.

**B4 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md:177-180` (D9) and `:210` (D11).
- Summary: the pin marker, an operator's choice that wins over the chain, lives in the account file's row. That file is a never-tracked cache under the hub's `.lym` (accountstore.go:1-2; lymdirs `ClaudeAccountsDirName`).
- A fresh machine, or a run moving to another owner machine, loses the pin silently, and the task returns to the chain. The record states neither that loss nor where a durable pin lives (the entry's `account` field).
- This pulls against PATTERN-lym-files: "Nothing a run, the orch or a landing depends on lives only under `.lym`".
- Fix: state the bound in D9 (the pin is machine-local and lost with the cache, and the entry's `account` field is the durable pin), or keep the pin in a tracked place.
- Evidence: accountstore.go:1-2 and :17-22; internal/lymdirs/dirs.go:52-58.

**B5 — LOW, design.** Location: `_lym/discussion/decision-record.md:149` and `:157-158` (D8).
- Summary: claude.pacing.rate_span is bounded only from above. A span shorter than the 15-minute minimum active time means a lone launch never reaches the minimum.
- Counterexample: with `rate_span: 10m`, an account running one session per key is cold forever: no rate, and at most 2 sessions admitted whatever its burn.
- Fix: refuse at load a rate_span shorter than the minimum active time, or derive the minimum from the span.
- Evidence: decision-record.md:149 and :157.

**B6 — LOW, design.** Location: `_lym/discussion/decision-record.md:194-197` (D10) with `:125-131` (D7).
- Summary: the first status line call removes the reservation, but the launch counts as active only from its activity stamp, which only PostToolUse and the compaction hooks touch.
- Before the session's first tool call, the launch can count as neither reserved nor active. In that gap another hub's admission sees the room as free.
- Fix: state that the first call stamps the launch's last activity at the call time, or that the reservation is removed only once the launch reads as active.
- Evidence: internal/shuttleengine/claudeengine/settings.go:57 and :483-486.

**B7 — LOW, design.** Location: `_lym/discussion/decision-record.md:83` and `:87` (D4).
- Summary: `lym claude run` passes the words after `--` to `claude`, and the record claims the child "never takes a print flag".
- Counterexample: `lym claude run A -- -p "&lt;text&gt;"` starts a headless claude through lym. No refusal is stated, and the interactive-spawn scan sees only static literals.
- Fix: state that a print flag among the forwarded words is refused, or drop the claim and state what the pass-through lets through.
- Evidence: pattern/PATTERN-reed-panes.md:17-29.

**B8 — LOW, consistency.** Location: `_lym/discussion/decision-record.md:55` (D2) with `:133-134` (D7).
- Summary: after `unregister n`, the sessions still running on `n` keep calling `lym claude statusline n`. Today `RecordStatusLine` refuses a number that is not registered, and D7 states the quiet outcome only for `default`.
- So the status bar shows an error on each tick and the reading is lost. The record does not say what such a call does.
- Fix: state that a call naming a number the registry lacks merges nothing, or merges the reading, and prints the bar's line without an error, as the `default` case does.
- Evidence: internal/shuttleengine/claudeengine/accountverbs.go:236-244.

**Tool calls**
1. The Claude Code 2.1.334 binary, searched for `refreshIntervalMs`, to pin the status line refresh setting D7 rests on. It found an unrelated key.
2. The same binary with `grep -E` and a byte locale. This failed on regex complexity.
3. The same binary with `/usr/bin/grep`, which showed the `statusLine.refreshInterval` schema (seconds, minimum 1), plus a grep of the orch watcher's strand-gone handling. Neither was in the manifest.
4. internal/orchengine/watcher.go:225-295 and `DecideStart`, to see whether a live watcher survives a relaunch it did not start (B3).
5. The function list of internal/dobbyengine/starts.go and PATTERN-dobby-runs, to see the steps between dobby's admission and the run's first launch for D10's lapse claim. They gave no finding.

I created no throwaway repository.
