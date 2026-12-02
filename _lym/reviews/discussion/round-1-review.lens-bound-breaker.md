```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I tried to break every bound, guarantee and existing-code claim in `decision-record.md`.

**Claims attacked:**
- D1 "renames through the value-rename step PATTERN-config-layers names": the entry's `account` field and the "every walk" claim are **broken** (F2).
- D1 "a number `n` reads as the `n`-th letter": **broken** for n > 26 (F9).
- D1 "legacy letter counts as listed": held, since the walk adds the letter and older builds are named in Open risks.
- D2 "refuses a number whose directory resolves to `~/.claude`": **broken** by the seed path (F5).
- D2 "a record holding no number seeds nothing": held.
- D2 "beside the hub registry": **broken** against the `lymdirs` contract (F10).
- D3 rationale "no machine file write, which no reconcile may make": held narrowly. `accountmigrate.go` does write the machine file at load, but it is no reconcile.
- D6 "reading a per-hub block keeps an account blocked at the upgrade from being picked again": **broken** across hubs (F7).
- D7 "an idle session's status line does not run, so it counts as burning nothing": the converse is **broken**, because a burning session can go unseen (F4).
- D7 "a call without `--kind`/`--launch` records its reading only": held. Such pre-change sessions stay outside the forecast until relaunched (F8).
- D9/D11 "a row set by hand is a pin; a row an `auto` pick writes only records": **broken** for stored rows (F1).
- D10 "two hubs' dobbies on one machine see each other's" reservations: **broken** by interleaving (F3).
- D10 "dobby starts a run only while an account can carry it", with a 10-minute lapse: **broken** by a late first launch (F6).
- D8 "admits when the forecast with that session's rate stays at or under the target": **broken** by the rate-less rule (F11).
- D12 "a passing orch is left alone; an orch with `default` fails the check": held.
- D13 "it changes only the orch's own account": **broken** for child beams' orchs (F12).
- D5 "its removal of gone hub launchers matches only hub launchers": held, since `Remove` takes only the `lym-hub-` prefix and the all-hubs launcher.
- D4's login-check skip: held, bounded by the registry because a number must be registered.
- D7 "samples and entries older than 24 hours are pruned" against the configurable `rate_span`: **broken** for a span over 24h (F13).

**Findings:**

**F1 — BLOCKING, design, D9 + D11 (`decision-record.md:140`, `:165`).** Stored rows cannot tell a hand pin from a launch-written row.
- `accountRow` holds only `Value` and `Account` (`internal/shuttleengine/claudeengine/accountrow.go:18-24`).
- A launch under a fixed setting already writes a row with `Value: "2"` (`rowAtLaunch`, `accountrow.go:50-51`; `resolveLaunchAccount`, `accountenv.go:93-102`).
- D9 says such a row is a pin that wins over the chain lookup, but nothing stored marks a row as set by hand.
- Counterexample: a task under beam P1 with `account: 2` launched before the upgrade, so its row is `{2,2}`. The operator then sets P1's `task_account: A`. The row reads as a hand pin, so the task stays on B and D11's inheritance is silently defeated.
- The same happens after the upgrade if a launch under a letter writes a row.
- The record does not say how a pin is recorded, or how an older row reads.

**F2 — MEDIUM, consistency, D1 (`decision-record.md:32-34`) and the Constraint at `:215`.** The existing value-rename step does not reach entries' `account` field, and it does not run on every walk.
- D1 says the rename of entries' `account` field runs "through the value-rename step PATTERN-config-layers names".
- That step, `carryMovedRunSettings`, renames values only in `run_settings` and in walked worktrees' `beam.yaml` (`internal/hubreconcile/doc.go:48-51`).
- An entry's `account` field is explicitly not `run_settings` (`pattern/PATTERN-config-layers.md:147-148`).
- The step also runs only "after a committed hub-wide write" (`doc.go:47`), not on every walk.
- The record must state that it extends the step to the `account` field and when the step runs. Otherwise the plan writer will reuse a step that never touches the field.

**F3 — MEDIUM, design, D10 (`decision-record.md:148-151`).** Admission is not stated to be atomic with the reservation write.
- The record says only that the reservation is "written under the session ledger's lock".
- Counterexample: dobbies of two hubs on Neve each read one active launch on account B. Both compute a forecast of 82% and admit. Both then write a reservation. The resulting burn gives 114%, past the target.
- The claim that they "see each other's" holds only for passes that do not overlap.
- Fix: the forecast read, the admit check and the reservation write happen in one hold of the ledger lock.

**F4 — MEDIUM, design, D7 + D8 (`decision-record.md:109`, `:118`).** A session that burns quota while its own status line is quiet is counted as idle.
- A handler session waiting on background forks burns quota through the forks while its main conversation makes no message updates. Its status line does not run, so after 10 minutes its launch is inactive.
- The forecast then counts its burn as zero, and dobby admits more runs.
- When the session wakes, the whole rise is assigned to whichever launches are active in that sample.
- The record states only the idle direction of the tool fact, and the design depends on the converse.

**F5 — MEDIUM, design, D2 (`decision-record.md:47-49`).** The registry seed lets through what `register` refuses.
- The seed takes every `~/.claude-account<n>` directory present.
- It does not apply register's refusal of a directory resolving to `~/.claude`, so a symlinked `~/.claude-account1 → ~/.claude` is seeded as registered. The same goes for a stale directory whose login was abandoned.
- Today's code shows such directories exist as a case: `accountLaunch` handles a number resolving to the default directory (`accountenv.go:108-121`).
- The seed's bound is unstated.

**F6 — MEDIUM, design, D10 + D9 (`decision-record.md:137`, `:152`).** A reservation can lapse before its first launch is seen.
- A reservation lapses after 10 minutes. The run's first launch counts as active only from its first status line call, which comes after its first message update.
- Counterexample: the first row's launch is delayed past 10 minutes, for example by worktree creation or a slot wait. Between the lapse and the first call, the account carries neither the reservation nor an active launch, and the next dobby pass admits another run onto it.
- D9 also does not say whether the first launch still takes a lapsed reservation's account.

**F7 — LOW, design, D6 (`decision-record.md:96`, `:99`).** An upgrade-time block is honoured only by the hub that recorded it.
- The per-hub block is read from "the told hub's per-hub record" only.
- Counterexample: hub LYMHUB recorded account 2 blocked before the upgrade. The scribe hub on the same machine reads the empty machine store plus its own empty per-hub record, so it picks account 2.
- The session hits the limit at once and costs one wasted launch before the switch records the block machine-wide.
- The rationale's guarantee holds only within one hub.

**F8 — LOW, design, D7 + D10 (`decision-record.md:110`, `:156`).** Sessions in flight at the upgrade stay unseen for their whole life.
- Their stored settings run `lym claude statusline '<n>'` without `--launch` (`internal/shuttleengine/claudeengine/settings.go:266-267`), and a resume line is never rebuilt (`claudeengine/doc.go`).
- So they never become active, contradicting D10's "count in a forecast only once active".
- Their burn is spread over new launches until they end.
- If such a call appends a sample, that sample can hold zero active launches, and D8's equal share over zero launches is undefined.

**F9 — LOW, design, D1 (`decision-record.md:31`).** The legacy number rule has no answer past 26.
- "A number `n` reads as the `n`-th letter" has no letter for n ≥ 27.
- `parseAccountNumber` accepts any positive integer (`accountconfig.go:66-73`).
- What a legacy `27` reads as, and what the walk writes for it, is unstated.

**F10 — LOW, consistency, D2 (`decision-record.md:42-43`).** "Beside the hub registry" conflicts with the `lymdirs` contract if read as "inside its directory".
- The hub registry's directory `HubsDirName` "holds the machine record of hubs and the area registry with their locks, and nothing else" (`internal/lymdirs/dirs.go:113-114`).
- If "beside" means inside that directory, D2 breaks that contract. The record should name a sibling directory.

**F11 — MEDIUM, design, D8 (`decision-record.md:124-125`).** The rate-less rule can admit sessions onto an account already past the target.
- "An account with no rate at all admits a session while … fewer than 2" does not say whether it also requires the used percentage to be under the target.
- Counterexample: just after the upgrade the sample log is empty, so there is no rate, while the usage store holds a five_hour reading of 95%. The account admits two sessions.

**F12 — MEDIUM, consistency, D13 (`decision-record.md:190`) against D11 (`:166`).** Changing the prime's account also moves inheriting beams' orchs.
- D13's bound says it "changes only the orch's own account".
- A beam's orch inherits "the nearest place above's account" (D11), so changing the prime's `beam.account` from A to B moves every inheriting beam orch.
- Counterexample: beam P1 sets no account. After the change its orch resolves to B, and D12's letter check relaunches it at P1's next beam-up.
- The bound is false as written.

**F13 — LOW, design, D7 + D8 (`decision-record.md:108`, `:126`).** A rate span over 24 hours reads pruned samples.
- `claude.pacing.rate_span` is a free Machine key, while samples are pruned at a fixed 24 hours.
- A span over 24h averages over samples already gone, and no bound or refusal is stated.

No throwaway repositories were created.

Tool calls:
1. Read `internal/hubreconcile/doc.go:40-60`, `RecordStatusLine` in `accountverbs.go`, and a resume grep. The manifest held only the grep hit for the rename, not its run condition or scope.
2. Grepped the readers of the launched account (`orchcli`, `reedengine`, `accountswitch.go`) and the writes in `accountmigrate.go`, to check D12's and D3's claims one hop past the manifest.
