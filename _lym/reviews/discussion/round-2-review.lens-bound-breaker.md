```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked every bound, guard and claim in the decision record and tried to break each with a concrete case.

**Claims attacked**
- D2, the root comparison leaves out only the run's own `.lym/` directory and git's: **broken** (B1).
- D2, effect positions (offset, then the next tmux call) order a write against the hook that reports it: **broken** (B2).
- D2, "Replay runs every command the run's own `settings.json` declares for that event": **broken** (B3).
- D3/D4, the stamp-time variable gives hook stamps and the edit-loop watch one time base: **broken** (B4).
- Constraints, the recorder refuses a recording that holds the credentials file's content or an account variable's value: **broken** (B5).
- D2, the mail-flag bound (the Stop delivery calls `lym` only when the flag stands, and a replay never creates it): held. The flag name comes from the strand-name variable, which D5's spawn does not set.
- D2, the index-change definition lets a commit's own index update and the merge's untouched index through: held. A partial `git add` followed by `git commit &lt;path&gt;` is refused, which is correct.
- D2, a commit is "a single-parent commit on the worktree's branch": **broken** (B6).
- D3, an unset seam keeps today's behaviour: held. `inputSleep` has only the two callers D3 names (`run.go:1614,1711`), and the real clock's Sleep is `time.Sleep`.
- D3, the stamp variable in `claudeengine.ScrubbedEnv` keeps it off reed's server: held. `TestEnvScrub_MatchesTmuxkitServerEnviron` does not break, since its environ lacks the variable.
- D3, the registry entry is picked by content, since entry files are named by pid: held.
- D4, a replay out of answers ends and never hangs: held. Reed's boot loop is bounded in real time (`lifecycle.go:516-560`), and the runner's deadline runs on the replay clock.
- D5, the hook verbs reach the world's `lym` through `PATH`: held. `hook-edit` "needs no hub and reads no config", so the spawn's working directory does not matter for it (`internal/shuttlecli/hookedit.go:31`).
- D7, the no-report end stays pinned in `internal/landingshed/fixerrun_test.go`: held. Its rows at 310, 328 and 336 want `fixerEndNoReport`, on `fakeFixerSeats`.
- D7, the review-capped halt comes before a further fixer turn: held. The rounds cap is checked before the rejected branch (`internal/landingshed/finalize.go:1471-1478`).
- D1, no `RecordReaders` reader is reached: held.

**Findings**

**B1 — BLOCKING, design — `_lym/discussion/decision-record.md:84`**
- **Summary:** D2 leaves only the run's own directory and git's directory out of the root comparison. lym also writes other files under the worktree's `.lym/` while a session lives, and the recorder would save those as agent "worktree writes".
- **Counterexample:** in `fixer-fixed`, the real fixer table runs its gate between turns while the session is still alive. The landing deps' `VerifyDir` is `verifytree.Dir(l.AnchorPath())` (`internal/loomcli/landingdeps.go:311`), so the gate's verify logs and records land in the bound root. Reed also creates and locks its state directory on every operation (`internal/reedengine/lock.go:199-203`, `e.stateDir()`).
- **Effect:** those files are either replayed into the queue rows as recorded content, which hand-writes another module's output against `PATTERN-test-stand-ins`, or a gate restore shows up as a deletion and every save is refused.
- **Fix:** leave every lym-owned path under the worktree's `.lym/` (and `_lym/` records) out of the comparison by its owning module's named path, or bound the comparison to the files the agent's tool calls name.

**B2 — MEDIUM, design — `_lym/discussion/decision-record.md:80`**
- **Summary:** a write first seen at a hook's snapshot takes the same position as that hook's invocation. D2 and D4 never order two effects that share a position.
- **Counterexample:** the agent Writes `a.go`, then the PostToolUse capture's snapshot is the first to show the write. If replay runs the edit hook before it fires the write, `RecordEdit` hashes the old content (`claudeengine/editrecord.go:62`, `FileContentHash`), and the edit-loop watch reads a wrong record. The same holds for a commit against the Stop hook.
- **Fix:** state that the file effects a snapshot shows fire before the hook invocation that took the snapshot.

**B3 — MEDIUM, design — `_lym/discussion/decision-record.md:60`**
- **Summary:** "Runs every command the run's own `settings.json` declares for that event" ignores each entry's matcher.
- **Counterexample:** with `ContextAfterCompaction` set, `SessionStart` has two entries, and both hold the recording command (`claudeengine/settings.go` `buildSettings`, the `nonCompactionMatcher` and `compactionMatcher` entries). Replaying a startup event therefore appends the event twice and also runs the compaction command. PostToolUse likewise runs the batching hook for tools outside `batchingNudgeMatcher`.
- **Fix:** say that replay runs only the entries whose matcher matches the recorded payload's tool name or source, as Claude Code does.

**B4 — MEDIUM, consistency — `_lym/discussion/decision-record.md:106` and `:141-142`**
- **Summary:** D3's stamp-time variable replaces only the `date` in the events recording command. D3's bound and D4 still say the variable stamps what feeds the edit-loop watch.
- **Evidence:** the edit records come from the `hook-edit` verb in the spawned `lym`, which stamps from `c.now()`, that is `time.Now` (`claudeengine/editrecord.go:69`, `claudeengine.go:71`). The watch folds those stamps against `run.clock.Now()` (`internal/shuttleengine/editloop.go:166`). In replay, the edit stamps are on the host wall clock while the runner is on the replay clock.
- **Fix:** add the edit verb's stamp to D3's stamp-time seam (it reads the variable when set), or drop the edit-loop watch from D3's bound and D4's "one time base", and state that edit stamps stay on the wall clock.

**B5 — MEDIUM, design — `_lym/discussion/decision-record.md:341-343`**
- **Summary:** the guard matches "the content of the config directory's credentials file", but a secret reaches a recording inside JSON strings.
- **Counterexample:** a transcript line or a captured PostToolUse payload (D2's hook kind) holds a tool result that quotes the credentials file. JSON-escaped (`\"accessToken\":…`), it never byte-matches the file's raw content, so the token is saved. A token value alone, without the rest of the file, also escapes a whole-content match.
- **Fix:** match each secret value (each token field of the credentials file and each account variable's value) in both its raw and its JSON-escaped form.

**B6 — LOW, design — `_lym/discussion/decision-record.md:74`**
- **Summary:** the commit kind requires a single parent, but not that the parent is the branch's prior HEAD.
- **Counterexample:** an agent's `git commit --amend` makes a single-parent commit that replaces HEAD. The recorder records it as a commit, and replay's committer stacks a new commit on top, so the replayed history differs from the recorded one.
- **Fix:** require the commit's parent to be the branch head at the commit's position, and refuse any other move as "any other ref change".

**Tool calls**
1. Grepped the callers of the hook verbs, `TestEnvScrub_MatchesTmuxkitServerEnviron`, `tmuxkit.ServerEnviron` and the rows of `internal/landingshed/fixerrun_test.go`, to check the scrub-pin claim and D7's no-report claim one hop past the manifest.
2. Read `internal/shuttlecli/hookedit.go`, reed's state-dir creation at `internal/reedengine/lock.go:195-205`, and the `VerifyDir` and `ScratchDir` wiring in `internal/loomcli/landingdeps.go`, to see what the spawned `hook-edit` verb reads and which lym writers sit in the bound root.
