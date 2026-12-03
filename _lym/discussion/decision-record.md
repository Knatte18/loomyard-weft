## Goal

Dobby starts a run only while a Claude account admits it, and an auto account is picked per fresh session

Takes: account-forecast's admit check, candidate order, reservation record and account overview, account-task-account's pin and lookup, and account-letters' pick record
Delivers: D10 whole: the capability's admit-and-reserve in one hold of the ledger's lock; dobby's start pass asks it before a task's run and leaves a refused task waiting; the overview names it as waiting for account room with the account and forecast; the reservation id reaches the run's first launch as its --launch id, which renews it, and the first status line call removes it; an engine without the capability is always admitted. D9's remaining steps: every fresh launch of an auto worktree picks anew over the hub's letters, or every registered number for an engine told no worktree; a run's first launch takes the reserved account while the reservation is open and the account is still a candidate; a resume stays on the account its run directory records, which the transcript lookup and transcript copy read; a resume recorded on default or an unregistered number relaunches on a freshly resolved account carrying the transcript; the usage-limit relaunch decides auto from the resolved setting; a launch writes only the row's pick record; a worktree's creation checks its setting resolves and picks nothing. The closing sweep of the account docs: claudeengine's doc.go, the beam and claude templates' comments and docs/overview.md's account passage
Exports: the relaunch on a freshly resolved account, which account-orch uses for the orch

## Scope

The part changes these packages:

- internal/shuttleengine/claudeengine (about 850 changed lines)
- internal/shuttleengine (about 480 changed lines)
- internal/dobbyengine (about 310 changed lines)
- internal/battencli (about 140 changed lines)
- internal/battenshed (about 60 changed lines)
- docs/overview.md (about 40 changed lines)

## Decisions

### D9 — `auto` is picked per fresh session

**Decision:** Every fresh launch of an `auto` worktree picks anew; the candidates are the hub's letters, while the hub sets no list every letter whose number the registry holds (D3), one per distinct number, or every registered number for an engine told no worktree, whose account holds a login and is not blocked by a usage limit.
The order is: first the accounts that admit the session (D8), the one whose seven_day window resets first, an account with no seven_day reading after every one with one,
a tie to the most five_hour room under the target, a tie again to the first letter;
with none admitting, the account with the most room under the target in its tightest window, since a forecast never stops a run.
A run's first launch takes the account its dobby reservation names (D10) while the reservation is open and the account is still a candidate, and picks afresh otherwise.
A resume stays on the account its run directory records, and the transcript lookup and a resume's transcript copy read that record, not the row; a fork shares its parent's session.
A resume of a run whose directory records `default`, or a number the registry no longer holds, such as a task run started before the upgrade,
relaunches with a resume on a freshly resolved account, carrying the transcript as D12 does for the orch.
A resume moves only there, in the usage-limit relaunch and in the orch relaunches of D12 and D13.
The usage-limit relaunch decides `auto` from the resolved setting, not from the row:
under `auto` it takes this pick with the blocked account excluded, after recording the block (D6); under a letter, or with no other candidate, it waits for the reset as today.
A worktree's row gains a pin marker, which only `lym claude account set <letter>` run in a task worktree writes, and `lym claude account set auto` there clears;
a row carrying it is a pin that wins over the chain lookup (D11), and a cleared row returns the task to the chain.
A launch and the usage-limit relaunch write only the row's pick record, the letter and number latest taken, for display.
A row without the marker, every row an older build wrote included, is no pin and is read only for display.
A worktree's creation checks that its setting resolves, refusing early, and picks nothing.
The pick by expiring quota and the threshold check are removed.

**Rationale:** The operator wants a run's next session to leave an account over its pace before the limit hits, and weekly quota left at its reset is lost, so the week that resets first is spent first within the five-hour pacing.

### D10 — Dobby starts a run only while an account can carry it

**Decision:** Before dobby starts a task's run, it asks the engine's account capability to admit and reserve one session of the run's first row on the task's resolved account:
under `auto`, the account D9's order takes among the admitting ones; under a letter, that account.
A refusal leaves the task waiting for its next pass, and `lym batten overview` names it as waiting for account room, with the account and its forecast.
The admission reads the ledger, the samples and the reservations, decides, and writes the reservation in one hold of the session ledger's lock,
so two hubs' dobbies on one machine see each other's.
The reservation records its own id, its account, and the kind and model of the run's first row, by which D8 rates it.
Its id reaches the run's first launch, which takes it as its `--launch` id (D7), so that launch's first status line call finds and removes the reservation.
That launch renews the reservation when it starts and takes the reserved account while the reservation is open (D9).
A reservation lapses 10 minutes after it was written or last renewed;
Claude Code runs the status line once at a session's start (D7), so a started launch removes its reservation well within the lapse.
An engine without the account capability is always admitted.
Runs in flight go on, and only a usage limit, never a forecast, stops a session.
Bound: pacing holds only dobby's run starts.
A hand `lym batten run` pass, an operator's own session (D4) and a running run's later sessions are not held, and count in a forecast only once active; the hub's run caps still apply on top and stay the way to hold starts by hand.
Reservations do not cross machines: an account shared by two machines is paced only through each machine's own readings.

**Rationale:** The board entry asks that only new starts wait; a run that stops halfway on a spent window costs more than one that never started.
Gating at the dobby, not at a session launch, keeps a running run's rows from stalling on a forecast.

### Added after Discussion (parent, 2026-12-02): Lettered accounts wait for config-version-skew

Decision: This motif is not ordered after config-version-skew, since it lands no code. When raddle splits the Sketch, every part that writes a letter to a board entry or beam.yaml depends on config-version-skew while that task is not landed, so no older build on another machine meets a lettered account it refuses. The Open risks line on it goes.

Rationale: config-version-skew is a draft task the operator has not released; ordering a design-only run after it would stall the design, while ordering the code parts after it closes the gap where it arises.

### Added after Discussion (arbiter, 2026-12-02): F15: the config-version-skew gap is closed by ordering the code parts, and its Open risks line goes

Decision: This design run is not ordered after config-version-skew (T7). When the Sketch is split into code parts, every part that writes a letter to a board entry's account field or to a beam.yaml (D1's walk and value rename) depends on config-version-skew while that task has not landed, so no older build on another machine meets a lettered account it refuses. As the entry 'Lettered accounts wait for config-version-skew' already states, delete the Open risks bullet that begins 'D1's walk writes letters that an older build on another machine refuses until it updates' in full, with no replacement line.

Rationale: config-version-skew is a draft task the operator has not released, and this run lands no code, so ordering the design after it would stall the design; ordering the code parts that write letters after it closes the gap where it arises. Recording the deletion as a named edit lets the next round's fixer remove the stale bullet without asking again.

## Constraints

- PATTERN-config-layers: every new key goes through `configengine` and is classified in its module's `ConfigSpec`; claude.account_numbers and the pacing keys are Machine keys, and claude.account_letters is refused in the worktree layer.
  The value rename of D1 runs in `hubreconcile`'s walk on every walk, its value-rename step extended to each board entry's `account` field,
  never in a machine file, which no reconcile touches.
- PATTERN-config-layers: beam.task_account is read only through `dobbyengine`'s one lookup, and the hub's default beam.yaml takes it no more than it takes account.
- PATTERN-lym-files: the machine-wide registry, usage store, session ledger and sample log are named only by `internal/lymdirs` under the per-user lym state directory; their locks come from `internal/lock`.
- PATTERN-tolerant-records: the registry, ledger, sample log and usage records are Go-written JSON read through `internal/state`, never refusing an unknown key.
- PATTERN-shuttle-provider-seam: the forecast, pick, ledger and admission live in `internal/shuttleengine/claudeengine`; dobby, batten and board reach them only through `shuttleengine`'s account capability.
  The registry, the launched-account record and the usage store reach `lym machine start`, `orchcli` and the overview only through that capability.
- PATTERN-child-processes: D4's `claude` child is logged and waited on.
- PATTERN-daemon-wakeups: a task waiting for account room is re-checked on dobby's own pass and adds no wait loop.
- PATTERN-refusal-way-forward: every new refusal names its way forward.

## Auto-mode assumptions

- The pacing target's default, 85% (D8), is the middle of the operator's 80–90%.
- A letter absent from the machine's map maps to its position (D3).
- The minimum active time's default, 15 minutes (D8), is a quarter of the rate span's default.
- Register creates a missing account directory and its links (D2).

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 2)
  - F3 (class decision, severity LOW, open in rounds 2)
  - dobby-reservation-lacks-kind-and-model (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- tier1: dobby leaves a task unstarted while no account admits it and starts it once a reading frees room, the overview names it as waiting for account room, a reservation written by one hub's admission is counted by another's,
  two admissions on one account that interleave admit no more than the forecast allows, and the run's first status line call removes the reservation (D10).
- tier0: the pick takes, among admitting accounts, the one whose seven_day resets first, an account with no seven_day reading after those with one, with none admitting the most room;
  it skips a blocked account, takes a reservation's account for a run's first launch only while the reservation is open, keeps a resume on its recorded account,
  relaunches a run recorded on `default` or on a number the registry lacks with a resume on a freshly resolved account, moves a usage-limited `auto` resume to another account,
  and keeps a pin-marked row over the chain until `set auto` clears it; a row an older build wrote with a number value does not override a changed entry `account` or a beam's task_account (D9).
- Review: the beam template's account comment, the claude template's key comments and `docs/overview.md`'s account passage describe letters, `auto`, task_account, the forecast and the pacing keys, and no longer name `default` or the thresholds (D1, D3, D8, D11).
- Review: `internal/shuttleengine/claudeengine/doc.go`'s account passage describes letters, the registry, the forecast pick and the status line's flags,
  and no longer names `default` or the thresholds (D1, D7, D9).
