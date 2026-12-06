```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes in `internal/battencli` with concrete inputs.

**Per function or branch: the case I ran, correct or not**

- `weaveTokens.plus`: known plus unknown, unknown plus known, zero plus zero. Correct.
- `transcriptFiguresOf`: no entries (Last = Started, tokens unknown); entries with a zero `At`; usage only on the final record. Correct.
- `sessionFiguresOf`: `"m.jsonl"` gives `"m"`; fork IDs keep `.jsonl`, and `filepath.Base` of a webster fork path matches them. Correct.
- `weaverAgents`, attempt with an empty StrandName: matches no session, even an unnamed one. Correct.
- `weaverAgents`, attempt with no BeganAt but a session: Start falls back to the session's start. Correct.
- `weaverAgents`, two sessions that carry the same strand name: last one wins in session-ID order. Wrong (finding F2).
- `websterAgents`, `CurrentBatch=0`: `st.Batches[0]` is nil, so the loop over unattributed forks is skipped. Correct.
- `websterAgents`, `MasterSessionID` empty or not found: master is nil and the fork in flight is dropped. Consistent with the doc comment.
- `websterAgents`, batch that goes fork, then recovery, then a re-begun fork: wrong outcome and wrong order (finding F1).
- `websterAgents`, master respawned after a crash: Merriam shows only the latest session (finding F3).
- `batchForks`, terminal batch with no recovery: last fork takes the batch status, the others show `ended`. Correct.
- `batchForks`, a fork transcript no session holds: label and outcome only. Correct.
- `recoveryOutcome` and the `running` flag:
  - live recovery batch: the last recovery shows as running. Correct.
  - `waiting` recovery batch: shows running while the child row runs. Acceptable.
  - re-begun fork batch: wrong (F1).
- `overviewBatchLines`:
  - Master first, then each batch's agents in order; the cursor `next` stays in step with how `agentRows` was built. Correct.
  - Batch with no agents shows `-`.
  - Total is master plus batches, with no double count, since the master's own tokens leave out its forks. Correct.
  - Agents keyed under a batch number that `Progress` does not list are neither drawn nor totalled. Consistent.
- `overviewAgentCells`:
  - outcome set with Last zero: the bare outcome word.
  - no outcome while the child does not run: `stopped` timed from Start to Last.
  - no outcome while the child runs: `running` timed from Start to now.
  - Correct.
- `overviewTokenCount`: 999 gives `999`, 999_999 gives `999k`, 1_000_000 gives `1.0M`. Correct; thousands round down and millions round to nearest, which is cosmetic.
- `columnWidths` and `alignedLine`: rows of mixed length, and no padding on the last cell. Correct.
- `weaveSessions.read`:
  - second read within 30 s returns the cache.
  - an error from `LocateSessions` for one dir: that engine and dir's sessions drop out until the next refresh. Transient.
  - partial last line of a transcript: the parser skips it (`claudeengine/usage.go:535`). Correct.
- `weaveSessions.parse`, cache hit on an unchanged Modified time and fork count:
  - a fork transcript of a non-live session that grows while its main transcript stays put keeps stale tokens until the main transcript is next written.
  - This applies to a Weaver attempt or recovery that is waiting on a subagent.
  - Transient (finding F5).
- `weaveSessions.parse`, live master session: parsed again on every refresh. Correct.
- `weaveSessions.parse`, `ReadSession` fails: the session is left out of this read, so its earlier figures vanish for one refresh. Transient, logged.
- `weaveSessions` cache entries: never evicted, even for a slug that leaves Run-Shed (finding F4).
- `resolveChildImplementer`:
  - `sessions` nil (`lym beam status`): batches only. Correct.
  - `runState` nil: batches only.
  - `LoadState` error: logged, batches kept. Correct.
  - Weaver passes no live IDs; webster passes the master's ID. Correct.
- `poll` and `Of`: `now` is threaded through. Correct.

**Findings**

- **F1. MEDIUM, design**, `internal/battencli/overviewweave.go:622-635` (`websterAgents`) and `:668` (`batchForks`).
  - Summary: on a webster batch re-begun as a fork after a recovery, the final status lands on the earlier recovery, the fork that finished the batch shows `ended`, and the agents are listed out of start order.
  - Evidence: `internal/websterengine/beginbatch.go:442-462`. A re-begin writes `Kind: "fork"` and carries `RecoverySessions` and `ForkTranscripts` over from the prior record.
  - Effect: `batchForks` gives the batch status only when `len(batch.RecoverySessions)==0`. `recoveryOutcome` gives it to the last recovery whenever the batch is terminal. Forks are always listed before recoveries, which contradicts the doc on `childWeave.Agents` ("in the order they began", `overviewweave.go:571`).
- **F2. MEDIUM, design**, `internal/battencli/overviewweave.go:581-599` (`weaverAgents`).
  - Summary: attempts are matched to sessions by strand name alone, and the sessions come from every session ever recorded under the task worktree.
  - Effect: when two sessions carry one name, an arbitrary one wins (map overwrite in session-ID order, which is a UUID order). The attempt then shows that session's time and tokens. If several attempts share the name, one session's tokens are counted once per attempt in the batch and total sums.
  - When names can repeat: an earlier Weaver run in the same pair after `lym weaver reset`, or a reed name reused once a strand is gone.
  - What I could not confirm: whether reed ever reuses a name. My last call did not settle it. The test fixture assumes numbered names (`overviewweave_test.go:50-51`).
  - Mitigation the code already has: `AttemptState.StrandGUID` and `BeganAt` could bound the match, and only the name is used.
- **F3. LOW, design**, `internal/battencli/overviewweave.go:638-658`.
  - Summary: after a crash respawn, Merriam's line shows only the session `MasterSessionID` names now. The earlier master sessions' own time and tokens are dropped from both its line and the total.
  - Evidence: `websterengine/state.go:95-98` says the ID is captured at each spawn. The test session `old.jsonl` (`overviewweave_test.go:83`) shows an earlier master whose own tokens appear nowhere.
- **F4. LOW, design**, `internal/battencli/overviewweave.go:717-722` and `:783`.
  - Summary: `weaveSessions.worktrees` keeps every task worktree's last read, with all parsed sessions, for the pane's whole lifetime.
  - Contrast: `DobbyRunCells.poll` drops a slug's cached pair when it leaves Run-Shed (`overview.go:416-422`); this cache has no matching drop.
- **F5. LOW, design**, `internal/battencli/overviewweave.go:792-795` (`parse`).
  - Summary: a session not named live is reused while its main transcript's Modified time and fork count are unchanged. A Weaver attempt or webster recovery blocked on a running subagent therefore shows frozen fork tokens until the main transcript is written again.
  - Evidence: `transcriptread.go:118` says Modified covers the session's own record only, not its forks.

**Tool calls**

1. `internal/websterengine/beginbatch.go:425-470`: whether a re-begin carries recovery sessions and sets `Kind` back to fork (for F1); my context lacked it.
2. `claudeengine/usage.go` grep: how `parseTranscript` handles a malformed or half-written line; my context lacked the parser body.
3. `internal/weaverengine/run.go` grep: where an attempt's StrandName comes from.
4. `internal/agentname/*.go` function list: the strand name grammar.
5. `internal/agentname/agentname.go` header and `Format`: the name format, to judge collisions.
6. `internal/reedengine/*.go` grep: whether reed suffixes or reuses names; this did not settle it.

I created no throwaway repositories.
