## Goal

lym report digest renders a span of the hub event record as a short summary grouped by entry

Takes: hub-event-record's span reader over the event file, and the board.
Delivers: D10 whole: lym report digest --since registered in internal/reportcli/cli.go, --since taking an RFC 3339 time or a duration back from now and defaulting to 12h; a summary grouped by entry of what landed, what runs or stands halted and at which row, what was chosen and why, and what waits for the operator (held runs, severe halts, merge-ready beams and split approvals from the span's Slack posts still open on the board); events with no entry in a group of their own; a span older than the retention bound printing what the record holds and where it starts.
Exports: nothing new.

## Scope

The part changes these packages:

- internal/reportengine (about 380 changed lines)
- internal/reportcli (about 80 changed lines)

## Decisions

### D10 — lym report digest

`lym report digest --since <time>` (new), registered in `internal/reportcli/cli.go`, reads the event record and the board and prints a short summary for the span:
grouped by entry, what landed, what runs or stands halted and at which row, what was chosen and why, and what waits for the operator:
held runs, severe halts, merge-ready beams and split approvals from the span's Slack posts that are still open on the board.
`--since` takes an RFC 3339 time or a duration back from now, such as `8h`; it defaults to `12h`.
Events with no entry, such as config changes, form a group of their own.
A span older than the retention bound prints what the record still holds and says where it starts.

Rationale: the operator reads one short summary on return; grouping by entry beats a time-ordered dump.

### Added after Discussion (parent, 2026-12-02): F21: D6's held set closes the first-tick window and the outage gap, with a named gap bound

Decision: In D6: (1) the full-left time stored is the time of the last recorded tick that read the prime at `full`, set on the first tick that reads it below `full`, so a bug note created at or after that last full tick and before the full-since time is held; the notes filed between the last full tick and the dip's notice are held on purpose. (2) The gap rule runs on every tick that records, whatever the prime's level: when a tick comes more than the gap bound after the last recorded tick, every unseen bug note created since that tick goes into the held set, so a dobby restarted below `full` holds what was filed while it was down. (3) The gap bound is one named constant, twice dobbyengine's `idleCeiling`, in place of 'two tick intervals'. The D1-D6 acceptance bullet gains one row: a bug note under a beam at `full`, created while the dobby was down with the prime lowered to `true`, is held when the dobby restarts below `full` and the prime then returns to `full`.

Rationale: Round 3's F21 named the two remaining paths and the unnamed bound; its fix stays inside D6's held-set design and widens no scope. Recorded by the parent under full autonomy so the round can be accepted at the hard cap with the finding settled in the record.

### Added after Discussion (parent, 2026-12-02): F22: D9's replay losses are reported from a failed push and from the dobby's catch-up pull

Decision: In D9's replay-loss bullet: (1) fabric returns the replay's lost and refused changes from `Bolt.Push` and `Bolt.PushRecorded` together with the push's error, accumulated over every replay the push's retries ran, and `syncBoard` and `pushOwnerCommit` append their events before they return a failed push's error as well as after a clean push; the plan writer picks whether the outcome rides in the return types or in the `Mutations` record the callers already pass. (2) `pullBoltForCatchUp` in internal/battencli/catchup.go is a fourth appender beside `pullBolt`, appending under a fresh board lock with D8's bounded wait after its pull returns. The pulls and pushes outside these four only log.

Rationale: Round 3's F22 named the two replays with no appender; its fix adds one carrier and one appender inside D9's design and widens no scope. Recorded by the parent under full autonomy so the round can be accepted at the hard cap with the finding settled in the record.

### Added after Discussion (parent, 2026-12-03): Shared hub event kind names

Decision: hub-event-writers and hub-event-digest both add one identical const block of new kinds to internal/hubevents/event.go, directly after the block ending with KindReplayRefused: KindRunStart run-start, KindLanding landing, KindHalt halt, KindChase chase, KindSeverePost severe-post, KindIntakeStart intake-start, KindIntakeConclusion intake-conclusion, KindTriage triage, KindSettle settle (stop-settling verbs and shed driver settlements), KindConfigChange config-change, KindSlackPost slack-post. The exact block, byte for byte, is in /home/knatte/Code/loomyard-LYMHUB/loomyard/.scratch/hub-event-kinds.md. The writers write their events under these names; the digest keys on them as hub-event-digest proposed.

Rationale: The two tasks run in parallel off hub-event-record and both need the names now; an identical block in both lets either land first and the second merge cleanly, with no wait between them.

## Constraints

- A Bolt commit replays by entry only when a registered replayer claims every path in it (`internal/fabricengine/replay.go`), and every append commits the event file.
  So the event replayer is registered in every process that registers the board's, before any line is written.
  A build older than this change replays such a commit through the fallback it takes today for any unclaimed Bolt path.
- `report` is a hub-wide config module per `lym config --help`; `report.event_retention_days` lands with its default in `internal/reportconfig/template.yaml`, so no run writes hub-wide config.
  `beam.intake_interval_min` and `beam.triage_wait_h` land in `internal/dobbyengine/template.yaml`.
- Clocks of a hub's machines may differ; the record orders by each line's own time and does not correct skew.
- Event text, an intake close reason included, may quote an outsider's issue; the record and the digest are data for the operator, and no agent acts on them.
- `PATTERN-github-auth`: every GitHub read goes through githubclient, and only the intake verbs close an issue.

## Auto-mode assumptions

- Every default, placement and release rule in D3, D6, D7 and D8 is an auto-pick; the support log's Question ledger records each with its reason.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - digest-renamed-entry-splits-group (class design, severity MEDIUM, open in rounds 1)
  - digest-wait-slug-keeps-colon (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D10: a tier0 reportengine test renders a digest from a fixture record and board, grouped by entry, with landed, halted, chosen-and-why and waiting-for-operator parts, and the note when the span predates the record.
