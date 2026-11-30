```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guard, ordering promise and claim about existing code in `decision-record.md`.

**Claims attacked**
- D2 render-before-record spends no spawn and leaves no attempt: held (`internal/shedarbiter/call.go:243-264`). A failure at prompt write or `Shuttle.Start` still leaves an empty attempt, and D4 covers that.
- D3 hand-over bound (a repeat at the same key and build hands back): held (`drive.go:513-520`, `handedOver`). A successor that hits the same refusal hands back.
- D3 rationale (an awaiting escalation reaches the arbiter before the hand-over rule): held (`driverules.go`, `decideDrive` row order).
- D3 "stale-build counts as no halt": held (`stopcount.go:69`).
- D3 when the successor spawn fails: broken, through D5 (F1).
- D4 "an empty strand_guid with no driver lock is safe to chase at once": broken (F7).
- D4 "a later attempt is a new stall": broken by D9 (F2).
- D5 "a declared wait holds the stall off", with a park mark counted as a declared wait: broken (F1).
- D6 bound (`beam.halt_chase_min` plus the quiet window): ambiguous (F14).
- D7 "the same bound" for a verify marker: broken (F12).
- D8 cites `reportengine.PhaseMedian` as giving the median, and its fallback is said to be rare: broken (F11).
- D9 "one chase per key never silences a stall", and the Constraint "changes nothing else in those three": broken (F2).
- D10 "one agent at a time" under the lock: held on one machine, broken across machines (F6).
- D10 and D15 bound on what the intake agent can do: broken (F5).
- D11 "one listing per interval": broken on re-exec (F10).
- D12 "its issues stay open" after a no-report timeout: broken (F13).
- D13 "an issue an outsider wrote never starts work": broken (F3).
- D13 token login read: unpinned, and its failure path is unstated (F4).
- D13 "each note is mailed once" never loses a note: broken (F9).
- D14 "only under `full`": broken across beams (F8).
- D14 order "recipe, profile and `depends_on` before release": held. `promoteTo` sets no release (`store.go:971-1021`).
- D15 "the intake name carries no slug, so the guard lets it through today": held (`taskguard.go:15-18`).
- Constraint on the root cause (a render failure fits every observation): held. The `loom: arbiter spawn` log line comes after the render, and the attempt is written before it (`call.go:243-269`).

**Findings**

F1. BLOCKING · design · `_lym/discussion/decision-record.md` D5 (also D3)
- Summary: D5 counts "a park mark" as a declared wait, but every hand-back parks the run, so D5 can never fire for a handed-back halt.
- Evidence:
  - `internal/sheddriver/drive.go:1226` says "Then the stop report is written, the run parked and the parent notified".
  - `drive.go:1246` says the hand-back "parks the run".
  - `drive.go:527-529` says a hand-over whose successor spawn fails "leaves the run parked".
- Counterexamples:
  - A halt handed back with no `settle:` stamp is parked, so it reads as a declared wait and is never chased.
  - The D3 hand-over whose successor fails to spawn stays parked. D4 does not apply because no attempt exists after D2. D6 and D8 do not apply because the run is not running. That stall is silent, against the Goal.
- Fix: count only the wait rows and dependency-wait parks as declared waits, never the drive's hand-back park.

F2. BLOCKING · design · decision-record.md D9 against D4 and the Constraints
- Summary: "One chase per stop key or row, and a later kind is covered and never chased" silences real stalls.
- Counterexamples:
  - **Second arbiter attempt.** Arbiter attempt 1 fails and D4 chases it. The orch resumes, and attempt 2 at the same stop key fails. D4 says its key is a new stall, but D9 records it as covered, so it gets no chase and no severe post.
  - **Driver dies after a slowness chase.** D8 or D6 chases a running row. The driver then dies past its respawn cap at that row, which is the existing driver kind, keyed per row. That stall is covered, so no chase goes out and, under `full`, no severe post either. The D6 and D8 kinds are never severe.
  - **Unanswered question.** An agent asks a creel question and goes idle. If D6 fires first, the question stall is covered. Its severe post is lost, although `contracts/orchrole/role-autonomy.md` (Full autonomy, "An agent's question") promises "lym itself posts as severe a question left unanswered past its chase".
- Contradiction: the Constraint says this task "changes nothing else in those three".
- Evidence: `severe.go:351-357` (driver stall keyed by row) and `severe.go:388-391` (question stall).
- Fix: let a kind that is more serious or that can go severe supersede a covered D6 or D8 chase, and key D4 per attempt in the precedence too.

F3. BLOCKING · design · decision-record.md D13 author check
- Summary: An outsider's text reaches triage through comments on an issue the token's own login wrote.
- Evidence:
  - The intake rules import each issue's comments into the entry body.
  - They also split a comment that is "a finding apart from its issue" into its own note naming the issue (`contracts/orchrole/role-intake.md`, the comment bullet).
  - `hubissues.IssueComment` records no author (`internal/hubissues/hubissues.go:50-54`).
- Counterexample: an outsider comments on a lym-filed issue. The split note, or the folded body, carries only the token-authored issue, so it passes D13 and the orch starts a darn light task from outsider text.
- Fix: record comment authors and treat a note holding any non-token comment like an outsider's issue, or leave every comment-derived note to the operator.

F4. MEDIUM · design · decision-record.md D13
- Summary: The token login "from the authenticated-user endpoint" is an unpinned tool fact, and the record does not say what triage does when the login does not read.
- Detail:
  - `githubclient` takes the token from `GH_TOKEN`, `GITHUB_TOKEN`, its cache or `gh auth token` (`internal/githubclient/doc.go:11`).
  - The record states nothing about how `GET /user` behaves for each token kind, and pins no doc or recorded output for it.
  - If the endpoint fails, it is unstated whether every note is left for the operator or whether triage stops.

F5. MEDIUM · design · decision-record.md D10, D11, D15
- Summary: Under `full`, any issue an outsider opens now spawns an intake agent with no operator step, and the only code bound is the create, promote and release guard.
- Detail: the record states no bound on the rest of what the agent can do. It can:
  - close any issue on outsider instruction;
  - upsert other entries' `run_settings`, `profile`, `depends_on` or body;
  - run `lym board merge`;
  - post creel mail.
- Evidence: `UpsertPayloadKeys` admits `run_settings` and `profile` (`internal/boardengine/store.go:625-630`); the fork limits in `role-intake.md` are prompt text only.

F6. MEDIUM · design · decision-record.md D10 and D12
- Summary: The verb never checks the owner machine.
- Counterexample: an orch on a machine that is not the prime's owner runs `lym board intake start`. The intake record lands in that machine's `.lym`. The prime's dobby on the owner machine never reads it, so the agent is never stopped at its timeout and no `[dobby intake]` line goes out.
- Fix: have the verb refuse off the prime owner machine, with a way forward.

F7. MEDIUM · design · decision-record.md D4
- Summary: An empty `strand_guid` does not mean no arbiter is running.
- Counterexample: the driver dies between `Shuttle.Start` and `recordStartedArbiter` (`call.go:270-275`). A live arbiter is left with an empty guid and no marker. D4 chases at once, and the orch settles the stop while the orphaned arbiter, which may edit and commit (`Deps.Worktree`, `call.go:66-69`), goes on in the same worktree.
- Fix: check for a live arbiter strand of the run before chasing, or stop the orphaned strand.

F8. MEDIUM · design · decision-record.md D13 and D14 against Scope Out
- Summary: Triage reads only the prime's `beam.autonomy`, but it lists bug notes from every run.
- Counterexample: a note filed by a run under a sub-beam at `true` or `false` is promoted and then started by that beam's dobby. That breaks Scope Out ("intake or triage under `true` or `false`").
- Fix: list only notes whose beam resolves to `full`.

F9. MEDIUM · design · decision-record.md D13
- Summary: Bug notes can be lost silently.
- Counterexamples:
  - A note created before the watermark and labelled `bug` later is never listed. Its `created` is also writable through upsert (`store.go:630`).
  - The record does not say whether a send that fails with `ErrNoOrchStrand` (`severe.go:37`) marks the note as mailed.
  - A mailed line the orch loses in a context cycle is never repeated.
- These break the Goal's "new bug notes reach the orch".

F10. LOW · design · decision-record.md D11
- Summary: The record does not say where the last listing time is kept.
- Detail: if it is in process memory, each dobby re-exec lists again at once, which breaks "at most one listing per interval".

F11. LOW · consistency · decision-record.md D8
- Summary: D8's cited symbol is a type, and its fallback is the common case for most recipes.
- Detail:
  - `reportengine.PhaseMedian` is a struct (`internal/reportengine/timing.go:123-127`). The median comes from `ComputeTiming`, through the unexported `phaseMedians` (`timing.go:448`).
  - Medians exist only for tapestry, jacquard, darn and hardener (`internal/reportengine/runs.go:27`). Motif, raddle, batten, pawl, arras and sampler runs always take the 180-minute fallback.
  - A pawl run at Beam-Await is outside the wait rows (`internal/beamcli/dobbydeps.go:969`). D8 chases it after 180 minutes, although it waits on its members by design.

F12. LOW · design · decision-record.md D7
- Summary: "The same bound" has no input for a verify marker.
- Detail:
  - `verifytree.Marker` carries no tier (`internal/verifytree/marker.go:33-41`), and `gateHoldBound` needs the hold's tier timeouts (`gatehold.go:200-214`).
  - `beam.gate_hold_factor: 0` turns the notice off (`gatehold.go:73`). The record does not say whether that also turns off the D7 stall.

F13. LOW · design · decision-record.md D12
- Summary: "Its issues stay open" is false for an agent stopped at timeout after it had already imported or closed some issues.
- Detail: the no-report line then names nothing of what was done.

F14. LOW · consistency · decision-record.md D6
- Summary: Two bounds are given: "held for `beam.halt_chase_min`" and "the notice's quiet window applies too".
- Detail: the record does not say which one starts the stall, or whether they add up. `RunNoticeDeps.Quiet` is the notice's own window (`runnotice.go:142-143`).

**Tool calls**
1. `grep` of park marks in `internal/sheddriver/drive.go` and the hand-back file: to learn whether every hand-back parks, which my context did not show.
2. `grep` of the arbiter `Judge` wiring and the wait reminder rows in `internal/beamcli/dobbydeps.go`: to see how the error is wrapped and which rows count as waits, also not in my context.
3. Read of the `handBackRun` parking and of `internal/battencli/drive.go:400-425`: to confirm the hand-back parks and to see how the arbiter error is wrapped.
