```yaml
lens: walkthrough
outcome: reported
```

Task: the walkthrough lens, running each decision's mechanism end to end on one concrete case.

**Decisions walked**

| Decision | Case | Purpose met |
| --- | --- | --- |
| D1 | `beam.autonomy` unreadable, orch moves a queued task | yes |
| D2 | `halts`: budget spent, every open BLOCKING finding deferred, then one open mechanical BLOCKING finding | **no** (W1) |
| D2, D9 | `halts`: idle stall through nudge, piecer and chase; gate stall through to knock-off | yes |
| D3 | Round still held after the hard cap's extra round, under this build's own records | yes |
| D4, D8 | Triage line at `full` that lists a bug note titled `Decision for x:` | **no** (W2) |
| D5 | Question forwarded by the old module, reply after the first tick, answered as `AUTONOMY` | yes; one read step does not exist as described (W8) |
| D5, D8 | Draft already offered before the upgrade | **no** (W3) |
| D6 | Child run as `ly:AUTONOMY`; `agentname.Parse` rejects the name, so it is no run agent, no orch and not the operator | yes |
| D7 | Outcomes started, mailed and dropped, plus a dobby restart after the start | yes; timers under a hold do not (W5) |
| D8 triage conclusion | Record that keeps failing to conclude | **no** (W6) |
| D8 intake | Issue 5 failed, issue 7 waits for vetting, issue 9 is trusted, next hour | **no** (W4) |
| D8 tidy | Removal succeeds, then the report mail fails | partly (W9) |
| D8 release | New draft, quiet window, `board get` before the mail | yes |
| D10 | Beam file with `task-from-note@full: operator`, and `off` in three layers | yes |
| D10 drift | Worktree mid-merge on the walk that drops `judge_ask_parent: false` | **no** (W7) |
| D10 notice | Changes in the hub file, a local layer and `run_settings` in one walk | **no** (W10) |
| D11, D12 | Toggle from `halts` to `full`; glossary `task` line | yes |

**Findings**

**W1: BLOCKING, design, `decision-record.md:60-62` (also 89, 94)**
- D2 has the budget accept backwards. The table ships `budget-accept` as `lym` at `halts` and `none` at `full`.
- So the arbiter's accept of a fully deferred round is already open at `halts` and closed at `full`. The record says "as at `full` today" and "At `halts` this opens an accept that today goes to the parent".
- The widening lands on hubs at `full`, and no notice tells them.
- The real change at `halts` is unnamed. `blocking-escalate` is `none` there, so today the Bouncer's soft-cap rule auto-accepts a round past budget whose open BLOCKING findings are not design-wrong. After the change that round escalates.
- Evidence: `internal/stopclass/actions.go` (`ActionBudgetAccept`, `ActionBlockingEscalate` rows); `internal/arbiterstop/budget.go:41,51`; `internal/loomcli/wiring.go:941`; `internal/shedadapters/bouncer.go`, `settleUndecided` and `softCapRule`.
- Fix: state the true direction, name the widening at `full` and the new escalation at `halts`, and correct the `halts` list and D10's notice.

**W2: BLOCKING, design, `decision-record.md:250-255`**
- One ineligible note makes the verb refuse, and the dobby's own lines contain such notes.
- `covered()` does not exclude a note titled `Decision for <slug>:`; only `sweepCandidates` does. At `full` every bug or enhancement note is covered, and each line lists every covered note, seen ones included.
- So one standing decision note with such a label is on every later triage line at its level. D8 says the verb "refuses one that is … titled `Decision for <slug>:`", and D6 sends any other failed verb to the orch. The triage agent then never starts on a triage line while that note stands.
- The same happens with a line that mixes a note under a `note-to-task@full: operator` cell with ordinary ones, since lines are split by level only. It also happens when a note is promoted between the listing and the start.
- Today the agent leaves such a note out and works the rest.
- Evidence: `internal/dobbyengine/triage.go`, `covered`, `sweepCandidates`, `postTriage` (`listed`); `beam-template-triage-agent.md` step 1.
- Fix: have the verb drop ineligible notes, start over the rest and name the dropped ones in its output, or have the dobby filter and split lines by the same rule. Refuse only when none is left.

**W3: MEDIUM, design, `decision-record.md:172` with 267**
- The carried `Offered` map cannot stop a repeat offer.
- Its values are 16-digit SHA-256 prefixes of the entries' JSON. The new comparison uses `revised`, a timestamp, so no old value matches and every standing draft is offered again after the upgrade.
- `Pending` has the same mismatch, so each wait restarts.
- Evidence: `internal/autonomyengine/release.go`, `offerFingerprint` and `offerDrafts`.
- Fix: on takeover, convert each carried slug to the entry's current `revised`, or have `release-offers` print today's digest.

**W4: MEDIUM, design, `decision-record.md:270-273`**
- The module is not handed the data its intake memory needs.
- **Failed issues:** the module must drop issue 5 once "a listing no longer shows that issue open". The verb prints only the strand, the report, the trusted issues and the waiting ones, so a left-out issue appears nowhere and the module cannot tell closed from left out.
- **Waiting issues:** only failed issues are passed to the verb. It lists every untrusted issue, so each concluded agent's line names issue 7 again, where today's listing leaves out one already named.
- Evidence: `internal/boardcli/intakestart.go`, `intakeStart`; `internal/dobbyengine/intake.go`, `listIntake` and `concludeIntake`.
- Fix: have the verb print the left-out issues that are still open, and take the already named waiting issues too.

**W5: MEDIUM, design, `decision-record.md:226-229`**
- The module's timers ignore the dobby's holds.
- Today the intake listing runs only while the dobby schedules: no anchor move, no adopt hold, no catch-up. The new per-tick call states no such condition, so an intake agent can start during an adopt hold or before a catch-up from origin.
- Evidence: `internal/dobbyengine/loop.go` (`scheduling`, `intakeStep` call); `intake.go`, `intakeStep`.
- Fix: say the timed intake runs only while the dobby schedules, and what the release offers do then.

**W6: MEDIUM, design, `decision-record.md:248-249`**
- A record that will not conclude mails the orch "on each conclusion attempt", and `runTriage` attempts a conclusion on every tick. A persistent failure, such as an unwritable state file, mails the orch about every 30 seconds.
- Today a hand-on posts once per strand.
- Evidence: `triage.go`, `runTriage`; `triageagent.go`, `postTriageHandOn` (`triageHandOnPostedStrand`).
- Fix: mail once per record and failure episode, and retry the conclusion silently.

**W7: MEDIUM, design, `decision-record.md:326-327`**
- The once-only drift carry misses worktree files.
- A worktree skipped as mid-merge on that walk keeps its tracked `judge_ask_parent: false` while the marker is written. The key is now live at both levels, so that run's judge asks no parent.
- The existing rename carries no marker for this stated reason.
- Evidence: `internal/dobbyengine/reinterpret.go`, `RenameWorktreeValues` comment; `internal/hubreconcile/walk.go`, `reconcileWorktree` (`MergeBlocked` skip).
- Fix: use a marker per worktree, or write the marker only once no worktree was skipped.

**W8: LOW, consistency, `decision-record.md:175-177`**
- The relay cannot read only some of the `AUTONOMY` mailbox. `ReadAll` hands over every unread message and marks them all read once the handler returns nil.
- Evidence: `internal/creelcli/goclient.go:163-171`.
- Fix: say the relay reads the whole mailbox and drops what is not its own.

**W9: LOW, design, `decision-record.md:284`**
- If the report mail fails after the removals, the retry finds the notes gone and reports them as skipped, so the orch never learns they were removed.
- Evidence: `internal/dobbyengine/tidy.go`, `settleTidy` (the notice is retried on the next tick).
- Fix: keep the removals in the module's cache until the mail goes out.

**W10: LOW, consistency, `decision-record.md:328`**
- "One reconcile notice naming every change" is not what the walk produces. Hub files, local-layer carries, worktree renames and `run_settings` each send their own mail, and local layers are per machine. The D1, D10 criterion checks for "the one notice".
- Evidence: `internal/hubreconcile/reinterpret.go`, `notifyReinterpretations` and `notifyCarried`; `walk.go`, `notifyMovedKeys` and `carryMovedRunSettings`.
- Fix: say which mail names which change.

**Tool calls**
- Searched `StrandNameEnv` uses and read `agentname.Parse`: my context lacked how a child named `ly:AUTONOMY` is judged.
- Read `goclient.go`'s read methods: my context lacked whether a selective read exists.
- Searched `Revised` in `boardengine` and `boardcli`: my context lacked what changes it and its resolution.

I created no throwaway repository.
