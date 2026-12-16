```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the decision record, tracing the code that already writes, resets or reads each state the decisions change.

**Paths traced**

D1, D3, D4
- `stopclass.Settle` callers (`sheddriver/stopidentity.go`, `landingrerun.go`, `hubview/inbox.go`): survive. `halts` and `full` already answer alike.
- Last triage tick's stored level in `dobbyengine/state.go`: survives through `ReadStampedLevel`.
- `AwaitsOperator` marks an older Bouncer wrote (`arbiterstop/extraround.go`): survive. The extra round overrides them, or the round is handed on.

D2
- `arbiterstop.RuleBudget`, the arbiter's budget accept: **breaks** (E1).
- The Bouncer's spent-budget path through `blockingEscalates` and `softCapRule`: **breaks** (E1).
- Knock-off post and the `Reach` read: survive.
- Piecer, nudge and `deliversBatchedAt`: survive.
- Drift halt on an unanswered ask: survives.

D5
- `orchroute` and the creel fallback: survive.
- Reply, settle and mark under `AUTONOMY`: survive. `Store.Read` takes a sender filter, so a narrow read is possible.
- Answerers in flight and held halts: survive.
- The `Offered` and `Pending` handover: **breaks** (E4).

D6
- The board guards on `<shortname>:AUTONOMY` (`IsRunAgentSession`, `checkRunLocks`, `hubWriteRefusal`): survive.
- `ActorFromEnv`: survives.
- Strands started by a child: survive. `stripIdentityEnv` removes the inherited name.

D7
- Triage memory, `LineOwed` and sweep marks: survive.
- The intake timer under the dobby's scheduling holds: **breaks** (E5).

D8
- `triage.json` as the board's write guard: **breaks** (E3).
- `startTriageAgent`'s clearing of a leftover record: **breaks** (E2).
- A legacy agent in the state record: survives.
- A tidy agent in flight across the upgrade: survives. Its report has no list, so it goes to the orch.
- `revised` as the change mark: survives for body, labels, deps and project.

D10
- `RenameWorktreeValues`, run settings and the order of the older reinterpretations: survive.
- The drift drop in worktree files, once behind a marker: **breaks** (E6).

**Findings**

**E1. BLOCKING, design, `decision-record.md:60-62` (also 94 and 401).** D2 has the budget rows the wrong way round, so it hides what changes at `full` and misreports `halts`.
- D2 says the arbiter may accept a round whose every open BLOCKING finding is deferred "as at `full` today", and that "At `halts` this opens an accept that today goes to the parent".
- The table ships `budget-accept` as `lym` at `halts` and `none` at `full`, and `RuleBudget` closes the accept for any other verdict. The accept is therefore open at `halts` today and closed at `full`.
- The change opens a weaker accept at `full`, and the record calls it unchanged.
- The real change at `halts` is `blocking-escalate`, `none` there today. A spent-budget round with an open BLOCKING entry that `softCapRule` now accepts or continues by itself will escalate instead.
- D10's notice would tell the operator the wrong changes.
- Fix: swap the two statements in D2, state the new accept at `full` with its bound, list the new escalation at `halts`, and have the notice name both.
- Evidence: `internal/stopclass/actions.go` rows `ActionBudgetAccept` and `ActionBlockingEscalate` (about 345-356); `internal/arbiterstop/budget.go:41-53`; `internal/loomcli/wiring.go:941`; `internal/shedadapters/bouncer.go` `settleUndecided` and `blockingEscalates` (about 1446-1600).

**E2. BLOCKING, design, `decision-record.md:244-249`.** A leftover triage record blocks triage for good, where today the next start clears it.
- Today `startTriageAgent` removes any standing record first, because one that stands is a crashed or reverted dobby's, or does not decode.
- D8's verb refuses while any record stands unconcluded. It gives a record that cannot be concluded one outcome: it "goes to the orch as a failed triage step on each conclusion attempt".
- No step removes it. A record an older build left after a crash between its record write and its state write has no GUID, directory or deadline, so the dobby can never conclude it.
- `concludeTriageAgent` runs every tick, so the orch gets the same mail every tick and no line starts an agent again.
- Fix: state what ends such a record. Past its deadline, or when it does not decode or lacks the new fields, the dobby stops the strand if it is named, hands the line on once, and removes the record.
- Evidence: `internal/dobbyengine/triageagent.go` `startTriageAgent` (the comment before `RemoveTriageRecord`) and `concludeTriageAgent`; `internal/dobbyengine/triage.go` `runTriage`.

**E3. MEDIUM, design, `decision-record.md:241-244`.** Keeping the owed hand-on in the triage record leaves the board's write guard open after the agent ended.
- `.lym/beam/triage.json` already exists as the record the board judges the triage strand's writes by. It "stands only while the agent works its listing".
- `endTriageAgent` removes it, so "the board refuses any later write of the strand", which covers a strand whose stop failed.
- D8 keeps that record standing with the owed hand-on, for as long as the orch is down. `checkTriageStrand` then still passes the strand's create and release writes while the line is also being handed to the orch.
- Fix: state that the guard closes when the agent ends, either by a mark on the record that `checkTriageStrand` refuses on, or by keeping the conclusion's facts in a second file.
- Evidence: `internal/boardengine/triageguard.go` `TriageRecord` and `checkTriageStrand`; `internal/dobbyengine/triageagent.go` `endTriageAgent`.

**E4. MEDIUM, design, `decision-record.md:172` with 267.** The carried `Offered` map cannot stop repeat offers.
- D5 moves `Offered` and `Pending` to the module "so it offers no standing draft again". `Offered` holds a 16-digit SHA-256 digest of the entries, and D8 replaces that digest with `revised`.
- A carried digest never equals a `revised`, so every standing draft is offered once more after the upgrade.
- A project's offer also rests on its members, and D8 names only one `revised` per draft.
- Fix: state that at takeover the module reads each carried slug's current `revised` as already offered, and that a project's offer compares its own and each draft member's `revised`.
- Evidence: `internal/autonomyengine/release.go` `offerDrafts` (the `record.Offered[unit.Slug] == fingerprint` test) and `offerFingerprint`.

**E5. MEDIUM, design, `decision-record.md:226-229`.** The module's intake timer drops the holds the dobby's own step runs under.
- Today intake runs only with no adopt hold, and it lists and starts an agent only while `scheduling` is true: no anchor change, no adopt hold and no catch-up from origin owed.
- D7 replaces that step with a timer called once a probe tick and names none of these holds. The `Tick` hook that drives today's module runs whatever the hold.
- `lym board intake start` checks only the owner machine and a live strand. An agent could then start and write a board not yet caught up, or during an adopt.
- Fix: state that the dobby calls the module's intake timer only where `scheduling` is true, as `intakeStep` requires today.
- Evidence: `internal/dobbyengine/loop.go` (the `scheduling` assignment, the intake call at 923-925 and the `Tick` call at 932-934); `internal/boardcli/intakestart.go` `intakeStart`.

**E6. MEDIUM, design, `decision-record.md:323-327`.** A once-only drop of `drift.judge_ask_parent: false` misses tracked worktree files.
- The walk skips a worktree that is mid-merge, and it sees only worktrees on this machine. `RenameWorktreeValues` runs on every walk for this stated reason: a once-per-hub or once-per-machine marker "would pass over a worktree".
- D10 puts the worktree-file carry behind a marker. A skipped or later-fetched worktree keeps `false`, which `halts` and `full` override today and which becomes live. Its judge then stores rulings without asking the parent.
- Fix: guard the worktree-file carry per worktree, or write the marker only once every worktree was walked and say what happens to one that appears later.
- Evidence: `internal/dobbyengine/reinterpret.go`, the `RenameWorktreeValues` doc comment (about 600-604); `internal/hubreconcile/walk.go` `reconcileWorktree` (mid-merge skip, about 441-448); `internal/driftengine/config.go:120-125`.

**Tool calls**
1. `internal/creelcli/goclient.go`, `creelengine/receive.go` and a grep for read and ack: whether a program can read part of its mailbox. My context held only the client's constructors and posts.
2. A grep of `StrandNameEnv` and `Starter` readers, and `agentname.go`: who reads the name D6 sets on children. My context held only the board and event readers.
3. `checkRunLocks` and the `Revised` writers: what moves `revised`. My context did not hold `runlock.go` or `dates.go`.
4. `internal/hubreconcile/walk.go:150-330` and the drift key categories: the order of the walk's carries. My context held only the later part of the walk.
5. The rest of `scopeChanged`, the full output of call 2, `configcli/hubwide.go` and `Store.Read`: the earlier results cut these off.

No throwaway repository was created.
