# Arbiter settles budget escalations; no unattended accept over BLOCKING

A review escalation of cause `budget` used to go straight to the run's parent.
The arbiter now takes it and settles it by fixed rules, or hands it on.
The run's `beam.autonomy` level bounds what may be accepted:
under `unattended`, `lym loom circling accept` refuses a round with an open BLOCKING finding or a red live gate,
and a Finalize halt whose fix reviews left findings open.

## What changes

- **Eligibility.** `arbiterstop.Eligibility` admits a pending escalation of cause `budget`.
  `arbiterstop.Stop` gains `Autonomy`, and the arbiter's prompt names the level.
- **Escalation facts.** The Bouncer's escalation record gains two frontmatter keys.
  `unreadable` marks an escalation raised over an input it could not read, and `live_red` records a red live gate.
  A record with neither key, such as one written by an older binary, reads as an unread input.
  The new `shedadapters.ReadEscalationFacts` reads the latest escalated round:
  its recorded decision, its open BLOCKING ledger keys, the BLOCKING findings the fixer report marks `deferred`,
  and whether the segment's one continue is spent.
  A missing, unparseable or stale fixer report defers nothing.
- **Budget rules.** `arbiterstop.RuleBudget` says whether accept and continue are open.
  An unread input closes both.
  Accept needs level `true`, a green live gate, and either no open BLOCKING entry
  or at least as many deferred BLOCKING findings as open entries.
  Continue closes once spent, or when there is nothing left to fix.
  The arbiter stencil gains these facts under `## Budget facts` and the order in which to apply the rules.
- **Closed decisions.** An arbiter `resume` verdict over a recorded decision that the rules close
  is handed on with cause `precondition`.
  Every arbiter hand-on withdraws such a decision, so the parent can record its own.
  The budget rules check only the arbiter call: a decision the parent records and applies with `lym loom resume`
  is not checked against them.
- **Deferred-findings note.** When the arbiter's `resume` goes on over an accepted budget round with open BLOCKING entries,
  at a row where the task's scope is closed (Code-Review and after), it leaves a board note listing them.
  The driver files it through the new `ArbiterSeam.FileNote` before the run goes on,
  and `lym loom arbiter` files the same note.
  A round the parent accepts itself files no note.
  A failed filing hands the stop back with the note's title and body.
  The arbiter itself gets no board grant.
- **Unattended Bouncer.** Under `unattended`, every perch settles as with `blocking_escalates` set.
- **Unattended accept.** The accept verb's refusal also covers a round with an unread input,
  and each refusal names a way forward.
  In the verb and the Bouncer, a level that does not read counts as `unattended`.

The recipes, the shed recipe spec, the Bouncer, driver and arbiter stencils, the orch role and `docs/overview.md`
follow the new route.

## Design decisions

- The ledger's keys and the review's finding ids have no mechanical mapping.
  Go decides which options the rules close, and the arbiter matches open entries to deferred findings.
  The count check in `RuleBudget` is therefore a floor, not proof that every open entry is deferred.
- The unattended refusal sits in the accept verb for every caller, so it binds the arbiter at any escalation cause.
- The refusal has no exception by finding class.
  An unattended decision escalation whose open BLOCKING entries are all of class `decision` cannot be accepted either:
  it takes another round below the hard cap, and waits for the operator at or past it.
- A report's staleness is judged by file modification time,
  so a checkout or restore that rewrites both files can make a stale fixer report read as current.

## To check by hand

- `unrecorded-decision-class-exemption-in-unattended-accept` (design, MEDIUM):
  the unattended accept left open BLOCKING entries of class `decision` out of what holds a decision escalation.
  Check that `unattendedAcceptHold` in `internal/loomcli/circling.go` now holds on every open BLOCKING entry,
  and that no exemption by class remains in its help or doc comments.

## Merge danger

**Door:** one-way
**Blast radius:** loom
