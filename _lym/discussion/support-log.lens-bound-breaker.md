```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens review of the decision record and support log for autonomy-presence-levels.

**Findings**

1. **BLOCKING — D8, the override bound.** The record says closing the local layer stops the orch from widening its own calls, and that only a tracked file "which the operator commits and review sees" remains. That bound does not hold.
   - Counterexample: the orch runs in the prime and can run `lym config beam --set autonomy_cells.end-review.full=orch`. A closed row refuses that one, but an open row such as `cancel` at `off` or `note-remove-merge` at `halts` takes it.
   - In the prime, `lym config <module>` writes and commits the Bolt file (PATTERN-config-layers). No review sees it, and no code stops an agent's strand: `realHubWriteGuard` guards only hub-wide modules, and beam is per-worktree.
   - Second path: any run agent can commit a beam.yaml override into its task worktree's tracked file. The per-task lookup reads that file first.
   - Only text enforces `set-autonomy`, which D7 itself states. The bound must either say that, or add a code guard such as refusing the key's write from an agent strand.
2. **MEDIUM — D8, per-cell resolution "at call time".** A task worktree's beam.yaml is a copy of its parent's file as it stood at the fork (PATTERN-config-layers). The lookup reads the task's own files first.
   - Counterexample: the operator removes an override from a beam's beam.yaml to take a call back from the orch. A running task forked earlier still holds the old cell in its own tracked file, and that cell wins because it is nearest.
   - The record's claim that an override reaches every caller at its next call breaks for running tasks. The record is silent on this.
3. **MEDIUM — D6.** The claim "the same parser of `knockOffHeader` reads the header" for all four openers is false.
   - `knockOffHeader` in `internal/slackengine/knockoffmention.go` accepts only `KnockOffPrefix` and the legacy prefix.
   - A thread reply under `[operator] held`, `split ready` or `merge ready` would not parse, so the parent's header would not be quoted. D4 makes a held round the main knock-off at `full`, so this matters.
4. **MEDIUM — D5, the marked-turn mechanism.** The record assumes the operator's mail always starts a turn as the prompt.
   - Creel types mail into the pane as a prompt only when the pane is idle. Mail is also handed over by hooks mid-turn, as the `[creel]` lines delivered by hooks show.
   - Counterexample: the operator's Slack message arrives while the orch is mid-turn on a notice. It arrives through a hook, so no prompt hook marks the turn, and the orch's answer never reaches Slack.
   - The reverse also happens: a marked turn that also handles a notice posts its whole final text, status included.
5. **MEDIUM — D7's test.** The test "fails on a `code` row no production Go asks Decide for" cannot be built as stated.
   - Some sites pass the action through a variable, such as `autonomyengine`'s `rowOf` map from item kind to row. A scan of `Decide` call arguments misses `resume`, `design-question`, `hold` and `release-draft`.
   - A scan of references to the constant instead would count `set-autonomy` as code-enforced, because `beamcli/autonomytable.go` references it to render key names.
   - The record must say which form the scan reads.
6. **MEDIUM — D2, `accept-held`'s unread column moving to `off`.** Before, an unread level answered `held`, and `circling.go` refused the accept. After, it answers `operator`, which code does not refuse.
   - An unread level at `full` now lets an orch accept over an open BLOCKING finding pass in code.
   - The record does not state this weakened guard or its bound, which the attack-surface rule requires.
7. **LOW — D2 and D10.** `circlingWayFull` and `circlingWayFinalizeFull` in `internal/loomcli/circling.go` end with "an accept passes once <autonomy key> reads a level whose verdict for it is not held". That is a way forward that changes the level, which D1 forbids.
   - Under an override that sets `held`, the way forward must name the override.
   - The record keeps the refusal but says nothing about its wording.
8. **LOW — D1's acceptance criterion.** "No production Go outside the toggle and the config verbs writes the autonomy key" is false today. `internal/dobbyengine/reinterpret.go` rewrites the key's value during reinterpretation, in its rename of `unattended`, `true` and `false`.
9. **LOW — D4.** "The dobby keeps reminding ... as it does today" holds only while the presence is slack.
   - If the operator types into the pane at `full`, the presence becomes terminal and the reminders stop, though the level stays `full`.
   - That is consistent with D1, but the "waits however long" claim depends on presence, and the record does not say so.
10. **LOW — D11.** The re-render claim holds for `lym config` writes: `touchesBoardSetting` matches the top-level key `autonomy_cells`. It does not hold for a hand edit of the Bolt beam.yaml, which D1 names as a way to set things. `AUTONOMY.md` stays stale until the next board write.

**Claims attacked**
- D1, presence never changes the level: held. D1's criterion that no Go writes the autonomy key: broken (8).
- D2, `held` reachable only by override: held. D2's unread move: weakens a guard (6).
- D4, the item waits however long: holds only while the presence is slack (9).
- D5, an unmarked turn never posts: held. D5's mark reaching every answer: broken (4).
- D6, the header parser: broken (3).
- D7, the enforcement test: not buildable as stated (5).
- D8, the allowlist bound: held. D8, the orch cannot widen its calls: broken (1). D8, resolution at call time: broken for running tasks (2).
- D9, an unread level falls back to the shipped table: held.
- D11, re-render on `lym config`: held. D11, re-render on a hand edit: broken (10).
- The circling way forward under an override: broken (7).

**Tool calls**
- One Bash call read the prompt hook in `internal/slackcli/hook.go`, `knockOffHeader`, `touchesBoardSetting` in `configcli.go` and `circlingWayFull`. My context held only `replyHook` and the subagents' summaries, not these spans.
