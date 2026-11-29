# Arbiter settles budget escalations; unattended never accepts BLOCKING

A review escalation of cause `budget` used to go straight to the run's parent.
The arbiter now takes it and settles it by fixed rules, and the run's autonomy level bounds what may be accepted.
Under the `unattended` level nothing accepts a round that holds an open BLOCKING finding or a red live gate.

## What changes

- **Eligibility.** `arbiterstop.Eligibility` admits a pending escalation of cause `budget`.
  `arbiterstop.Stop` gains `Autonomy`, read through `hubgeom.Autonomy` (over `dobbyengine.LookupAutonomy`) where `CheckStop` builds the stop.
  The arbiter's prompt names the level.
- **Escalation facts.** The Bouncer's escalation record gains two frontmatter keys.
  `unreadable` marks an escalation raised over an input it could not read; a budget escalation with no detail is always one.
  `live_red` records the round's live gate as the `LiveRed` seam answered.
  The new `shedadapters.ReadEscalationFacts` reads, for the latest escalated round:
  the recorded decision, the open BLOCKING ledger keys, the BLOCKING review findings that the round's fixer report marks `deferred`, and whether the segment's one continue is spent.
  A missing fixer report, an engine-written one, or one older than the round's review defers nothing.
  The continue counts as spent when an earlier round's circling decision is `continue`, has cause `budget` and is not automatic.
- **Budget rules.** `arbiterstop.RuleBudget` says which of accept and continue stay open.
  An unread input closes both.
  The accept needs level `true`, a green gate, and either no open BLOCKING finding or a current fixer report that defers one.
  The continue closes once spent, or when nothing is left to fix.
  The arbiter's prompt lists these facts under a new `## Budget facts` section.
  The stencil gives the order: hand on over an unread input; accept when every open BLOCKING entry is deferred and the accept is open, and hand on when it is closed; otherwise continue once, and hand on when the continue is closed or refused at the hard cap.
- **Go check of the arbiter's decision.** A resume at a budget escalation whose recorded decision the rules close is handed on with cause `precondition`.
- **Deferred-findings note.** An accepted budget round with open BLOCKING findings, at a row where the scope is closed (Code-Review and after), leaves an `ArbiterNote` on the outcome.
  The driver files it through the new `ArbiterSeam.FileNote`, which the loom driver wiring backs with `boardengine.UpsertTask` as kind note.
  The note's slug is derived from the task, row and round, so a second filing rewrites the first.
  A failed filing hands the stop back.
  The arbiter's own settings gain no board grant.
- **Unattended Bouncer.** `BouncerConfig.Unattended`, fed from `shedrecipe.Env.Unattended`, makes every perch settle as with `blocking_escalates` set.
- **Unattended accept verb.** Under `unattended`, `lym loom circling accept` refuses, whoever runs it:
  - a Bouncer round with an open BLOCKING finding, a red live gate or an unread input;
  - a Finalize halt whose fix reviews left findings open, via the new `landingshed.FixReviewOpenFindings`.

  Each refusal names `beam.autonomy` and a way forward.

## Design decisions

- The ledger's keys and the review's finding ids have no mechanical mapping.
  So Go decides what the rules close, and the arbiter matches open entries to deferred findings within what stays open.
  Go then refuses a resume over a closed decision.
- The unattended accept refusal sits in the accept verb for every caller, so the arbiter at any cause and every other caller meet the same bound.
  At a `decision` escalation, open BLOCKING entries of class decision do not count, since that accept rules on them.
- The live gate is read once, when the Bouncer writes the escalation record.
  Only hardener rounds wire a `LiveRed` seam; every other perch reads green.
- A Finalize fix-review halt models no separate gate: a rejecting fix review's open findings stand for it.
- When a resume is handed on over a closed decision, the decision file stays on disk, and the hand-on question says that a resume would apply it.
- The orch's role text for `unattended` is not part of this change.

## Tests

- `arbiterstop`: budget eligibility, `CheckStop` carrying the level, and a `RuleBudget` table across levels and facts.
- `shedadapters`: the record's marks round-trip, `ReadEscalationFacts` over report freshness, spent and automatic continues and unread inputs, the unattended Bouncer escalating instead of auto-accepting, and the marks a Bouncer escalation writes.
- `shedarbiter`: the prompt's level and budget facts, resume preconditions over closed decisions, and the deferred note through the seam.
- `loomcli`: unattended accept refusals and passes at Bouncer rows and Finalize.
- `sheddriver`: a resume files its note once, and a failed filing hands back without resuming.

## Merge danger

**Door:** two-way
**Blast radius:** arbiter
