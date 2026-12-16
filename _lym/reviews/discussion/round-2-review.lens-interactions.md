```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens on the round-2 Discussion record. I checked every pair of decisions that share state, plus the criteria and constraints.

**Pairs checked**
- D1 × D2, D3 (an unread level answers `halts`; core rules at every level): held
- D1 × D6 (unread level, module off): held
- D2 × D3 (budget rule, hard cap, removed `held`): held, bar the continue wording (I9)
- D2 × D5 (knock-off and hold on `settle: operator`): held, one post
- D2 × D9 × the `stall-watch-fixes` constraint: held
- D2 × D10 (`judge_ask_parent` default and drop): held
- D3 × D5 (taken-over held rounds): broken for leftovers (I11)
- D4's "only on such a mail" × D4's `research-note` row: broken (I2)
- D4 × D7 × D8 (the line's notes against the verb's per-note refusals): broken (I1)
- D4 overrides × D10 fold and drop: held
- D4 `AllowedOverrides` × the closed rows D4 keeps: unclear (I10)
- D5 takeover × D8 `revised` (offer memory): broken (I3)
- D5 mailbox read × D6 mail under the same name: broken (I7)
- D5 stale relay × D7 lines: held, same process
- D6 "a `full` project under a `halts` worktree" × D7 sweep line × D8 verb bound: broken (I4)
- D6 `operator` branch × D7 intake timer: unstated (I12)
- D6 caller name × D8 verbs and the triage and intake records: held
- D6 level change × D8 agent in flight: held, since the dobby concludes it
- D7 outcomes × D8 "on each conclusion attempt": broken (I6)
- D7 hand-over retry × D8 tidy removals: broken on retry (I8)
- D8 triage record × the board's triage guard: broken (I5)
- D8 triage record × the older build's state entry: ambiguous (noted in I5)
- D8 intake × D7 owed line: held
- D11, D12 × D4 to D8: held
- D12 and Open risks × the added F25 entry: broken (I13)
- Criteria against decisions: D1, D4, D5, D6 and D11 held; the D2/D3 arbiter criterion is broken (I9)

**Findings**

**I1 — BLOCKING, design, decision-record.md:250-255 (D8), with D4:146, D6:207 and D7**
- **Summary:** The verb refuses a line for any single unsuitable note, but the dobby's triage line is filtered more loosely. One such note sends every line to the orch as a failed step.
- **The title case:** `covered()` never checks for the `Decision for <slug>:` title; only `sweepCandidates` does. `postTriage` lists every covered note not held, seen ones included. At `full`, one covered bug or enhancement note with that title is on every triage line, so the agent never starts from one.
- **The cell case:** Lines are grouped by level alone. A root-driven beam's `note-to-task@full: operator` puts notes with `module` and `operator` cells on one line. The verb refuses it, and the failure mail "gives the orch the step for that line's notes", the operator's notes included.
- **Evidence:** `internal/dobbyengine/triage.go:99-119, 384-402, 513-560`.
- **Fix:** State that the dobby builds the line with the verb's own filters and splits it by the `note-to-task` verdict. Or have the verb leave out an unsuitable note and name it.

**I2 — BLOCKING, design, decision-record.md:146 (D4)**
- **Summary:** "At `full` the orch bundles, promotes or skips a note only on such a mail" contradicts the `research-note` row, `orch` at `full`. Triage and sweep lines both leave out a research note the orch promotes, so no mail ever hands it over and the note waits forever.
- **Evidence:** `internal/dobbyengine/triage.go:114, 130-135, 389`; `internal/heddleengine/board-policy.md:53-54`.
- **Fix:** Except the steps the `research-note` and `note-remove-merge` rows give the orch.

**I3 — MEDIUM, design, decision-record.md:172 (D5) × 265-267 (D8)**
- **Summary:** D5 moves `Offered` and `Pending` so the module "offers no standing draft again", but those maps hold SHA-256 fingerprints and D8 compares `revised`. Every standing draft therefore reads as changed and is offered again.
- **Also:** A project offer's digest covers the project and each member. D8 gives one `revised` per draft and does not say what a project offer compares.
- **Evidence:** `internal/autonomyengine/release.go:341-361, 259-271`; `internal/boardengine/dates.go:20-53`.

**I4 — MEDIUM, design, decision-record.md:210 (D6) × 225 (D7) × 252-253 (D8)**
- **Summary:** For a project at `full` under a `halts` worktree, D6 says there is no module and the steps wait for the operator.
- **What happens instead:** D7's sweep condition is the note's cell, which reads `module`, so a sweep line goes out anyway. The relay then has only a `module` verdict for it, and no decision says which instruction that gives. The verb's cell check also passes for an orch there.
- **Evidence:** `internal/dobbyengine/triage.go:349, 367-370`; `internal/autonomyengine/item.go:113-121`, where `lym` renders the orch frame today.

**I5 — MEDIUM, design, decision-record.md:241-246 (D8)**
- **Summary:** The triage record is also the board's write guard for the strand. Today it is removed when the agent ends, and the owed hand-on lives in the state record. D8 keeps it standing while a hand-on is owed, so a strand whose stop failed keeps its create and release writes. The record states no bound for that.
- **Also:** An older build's agent has both a bare triage record (strand, listing, releases) and a state entry. D8 concludes from each and does not say which wins.
- **Evidence:** `internal/dobbyengine/triageagent.go:676-689`; `internal/boardengine/triageguard.go:20-30, 111-134`.

**I6 — MEDIUM, design, decision-record.md:248 (D8) × 220-222 (D7)**
- **Summary:** A record the dobby cannot conclude goes to the orch "on each conclusion attempt". An attempt runs every tick, so a standing failure mails the orch every tick with no bound, although D7 marks a mailed line's notes at once. Today a failure is logged once per episode and a hand-on posts once.
- **Evidence:** `internal/dobbyengine/triage.go:439-440`; `internal/dobbyengine/triageagent.go:557-592`.

**I7 — LOW, design, decision-record.md:175-177 (D5) × D6**
- **Summary:** The relay is to read only some messages in the `AUTONOMY` mailbox and leave the rest "as creel holds it". Creel's read hands over every unread message and acknowledges them together or not at all, so this needs a creel change the record does not name.
- **Evidence:** `internal/creelcli/goclient.go` `ReadAll`; `internal/creelengine/verbs.go:358-380`.

**I8 — LOW, design, decision-record.md:278-285 (D8) × D7**
- **Summary:** If the mail after the tidy removals fails, the dobby hands the report over again. The module then finds the notes gone and reports them as skipped, not removed. D7's outcomes cover only triage notes.
- **Evidence:** `internal/dobbyengine/tidy.go:367-385`.

**I9 — LOW, consistency, decision-record.md:62-63 and 432-434 (D2, criterion)**
- **Summary:** D2 hands "every other such round" to the parent and the criterion repeats it for an undeferred BLOCKING finding or a red gate. D2 also keeps the segment's one continue, which the arbiter takes first while it is unspent. The criterion needs "once its continue is spent".
- **Evidence:** `internal/arbiterstop/budget.go:55-62`; the budget rules in `contracts/stencils/loom/loom-template-arbiter.md`.

**I10 — LOW, design, decision-record.md:152-155 (D4)**
- **Summary:** The override rule opens every `operator` or `orch` cell and lists its exceptions, without saying that `feature-note`, `set-autonomy`, `profile-or-project`, `end-review` and `vet-issue` stay closed. Read literally, `set-autonomy@full: orch` becomes allowed.
- **Evidence:** `internal/stopclass/actions.go`, the `noOverride` rows; `internal/stopclass/cells.go:146-155`.

**I11 — LOW, design, decision-record.md:170-171 (D5) × 109 (D3)**
- **Summary:** D5 takes over "held halts", but an `Escalated` entry that still owes its hold or line rests on the held-round read D3 removes. Nothing says it is dropped.
- **Evidence:** `internal/autonomyengine/held.go:213-246`.

**I12 — LOW, design, decision-record.md:203 (D6) × 226 (D7)**
- **Summary:** With `intake@full: operator`, D6's `operator` branch would mail the orch at each `beam.intake_interval_min`. Nothing says the timer item is silent there.
- **Evidence:** `internal/dobbyengine/intake.go:81`, where the timer does nothing without the cell today.

**I13 — LOW, consistency, decision-record.md:364 and 412-414**
- **Summary:** The added F25 entry settles promote and release and says the Open risks line goes. That line still stands, as does D12's "should the parent give them to the module" condition.
- **Evidence:** `decision-record.md:368-372`.

**Tool calls (3)**
1. `creelcli/goclient.go` and the creel read verb: whether a selective read exists, which the `reply.go`, `chase.go` and `fallback.go` reads did not show.
2. Readers of the intake `Starter` field and writers of `Revised`: the effect of the module's caller name, and the meaning of `revised`.
3. `internal/boardengine/dates.go`: what changes `revised`, one hop past the second call.

No throwaway repository was created.
