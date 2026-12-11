```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked how the record's decisions interact with each other, and how each acceptance criterion and constraint fits the decisions it touches.

**Findings**

1. **MEDIUM — D6 × Constraints (sole parser) × D5: the header parser reads only one of the four knock-off kinds.**
   - D5 defines four knock-off kinds: knock-off, held, split ready and merge ready.
   - D6 says a thread reply under any of them is forwarded with the parent's header, read by "the same parser of `knockOffHeader`".
   - That parser only strips `KnockOffPrefix` or the legacy prefix (`internal/slackengine/knockoffmention.go`, `knockOffHeader`). An `[operator] held <slug>:`, `split ready` or `merge ready` parent returns `ok=false`.
   - So a thread answer under a held post reaches the orch with no header. That misses D6's purpose for the held runs that D4 says wait.
   - The record does not say the parser must widen to all four openers. Both D6 and the sole-parsers constraint need it to.

2. **MEDIUM — D1 acceptance criterion × existing reinterpretation (and the PATTERN-config-layers constraint).**
   - The D1 Review criterion says no production Go outside `beamcli`'s toggle and the config verbs writes the autonomy key.
   - `internal/dobbyengine/reinterpret.go` (`carryAutonomyRenames`) writes it with `configengine.Set`. It renames `unattended`/`true`/`false` to their new values, and PATTERN-config-layers' reinterpretation rule requires that.
   - The criterion is false on the merge base. A reviewer holding it would ask the run to break a pinned PATTERN mechanism.
   - Fix: exempt value-preserving reinterpretation renames, or reword the criterion as "no code picks or changes a level".

3. **MEDIUM — D2 × D9: an override can make the unread column more permissive than the resolved cells.**
   - D2 sets `accept-held`'s unread column to `off`, the shipped most restrictive column (`operator`).
   - D9 applies no override at an unread level.
   - With the D8-allowed override `accept-held.full: held` in force, a full-level task whose level fails to read answers `operator`. The orch may then accept on the operator's word, while a read level would refuse.
   - D9's bound ("never more than the shipped unread column") holds against the shipped table but not against the resolved one.
   - The old reason for an unread column of `full` was exactly to keep a held accept held.
   - The record is silent on whether an unread level should take the most restrictive resolved column.

4. **MEDIUM — D8 × D11: the overview can disagree with what running tasks resolve.**
   - D8 resolves per cell from the nearest worktree file, the task worktree's tracked beam.yaml included.
   - PATTERN-config-layers says a task worktree forks its beam.yaml from its parent as it stood at the fork. Any cell a beam set before the fork is then frozen in each forked task's file and shadows later edits.
   - D11's `AUTONOMY.md` renders only the root's chain, and `lym beam autonomy` the worktree it runs in.
   - After the operator changes a beam's cell, the page and the orch's `lym beam autonomy` in the prime show the new verdict. A running task's code sites (circling accept, the autonomy module) still answer the old one.
   - This breaks D8's claim that the operator changes a cell through config, unless the record excludes the task worktree file or says the override reaches only tasks forked afterwards.

5. **LOW — D5 bound × restart paths: a stale mark can post the wrong reply.**
   - D5 marks a turn on its prompt and clears the mark when the turn-end hook posts.
   - `replyHook` returns early on an empty reply, on a presence other than slack and on the button being off. If the mark is cleared only on posting, it survives those exits and a session restart mid-turn.
   - The next unrelated turn's reply then posts to Slack, which breaks D5's bound that only a marked turn's reply posts.
   - The record should say the turn-end hook clears the mark on every exit.

6. **LOW — D5 × D10: mail arriving mid-turn is never marked.**
   - D5 marks only a turn whose prompt is the relay's mail.
   - `[creel]` mail is also delivered by hooks into a turn already running. An operator Slack message that arrives while the orch is busy is then never the prompt of its own turn, and its answer posts nothing.
   - D10 has also dropped the `[operator]` opener path, so that answer never reaches Slack. The record is silent on this case.

7. **LOW — D12 × D3: the new `halts` glossary line contradicts D3.**
   - The line says the orch "settles every run-level call and reports it in the pane".
   - D3 has `accept-clean`, `decision-add`, `hold` and `promote-sketch` report nothing.

**Pairs checked**
- D2 × D8 (allowlist over the moved rows): held.
- D2 × D9 (unread column with overrides): broken (finding 3).
- D2 × D4 (held-round-hold reachable only through an override): held.
- D2 × D7 (`accept-held` is code, `scope-note` and `queue-move` are text): held.
- D3 × D8 (an `orch` override keeps `reports`): held.
- D3 × D12 (glossary): broken (finding 7).
- D1 × D8 (`set-autonomy` closed to overrides and naming the cells key): held.
- D1 × AC/reinterpret: broken (finding 2).
- D4 × D5 (held lines count as knock-offs, reminders): held.
- D5 × D6 (thread answer marks the turn, reply posts without a header): held, apart from findings 1, 5 and 6.
- D5 × D10 (opener only on knock-off lines, `creel post` kept): held, apart from finding 6.
- D6 × sole-parsers constraint: broken (finding 1).
- D7 × D9 (the scan survives the `Decide` signature change): held.
- D7 × D10 (text rows reached through the row-id prose): held.
- D8 × D11 (BoardSettingKeys re-render; root chain against task files): broken (finding 4).
- D8 × D9 (refused cell reads as unset; `Decide` resolves it): held.
- D8 × PATTERN-landing (`end-review` closed): held.
- D10 × PATTERN-autonomy-module (prompt is the same at every level): held.
- AC D2/D9 circling test × D8 `held` override: held.
- AC D5 × D5: held.
- AC D8 (`run_settings` and local layer refused) × D8 Guard: held.

**Tool calls**
- One Bash call: read `knockOffHeader` in `internal/slackengine/knockoffmention.go` and `carryAutonomyRenames` in `internal/dobbyengine/reinterpret.go`. My context held only a subagent's summary of the parser's scope and a grep line for the reinterpretation write.
