---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The wait-by-design paragraph and line 99's sentence are gone, and the AC rows were replaced as proposed. Counting each declared wait only in the state it waits in leaves no declared wait that holds a halt off, so D5's condition drops the declared wait, its AC row that each declared wait holds the halt unchased is cut, and the raddle interactive/perch halt row is replaced by a row that a halt at a wait-reminder row is chased. The plan-writer note about the wait-by-design check is cut. The relayed escalation text says the drive hands back, relaying its notice when it has one, since a failed notice render takes the plain hand-back rule (internal/sheddriver/driverules.go:299-302). It does not name batten-driven runs, since internal/battencli/drive.go:400 says a batten stop never awaits a review escalation."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "D15's guard and its AC rows are as proposed. D13 lists a grown note again in every case, for triage when the added issues are token-authored, so D14's promote rule never strands it. D13 and D14 count only issues no mailed note held, because `lym board merge` carries the folded notes' issues onto the kept note (internal/boardengine/store.go:1360). Without that, the proposed rule would forbid the promotion D14's bundle bullet makes right after its merge. The stencil also turns a fold refused because its entry is a task into a new note."
  - id: F4
    disposition: fixed-differently
    reason: "The seen set, seeding, Auto-mode line, support-log ledger line and AC rows are as proposed. Past the seeding, a note enters the set only once its send succeeds. A note under a beam that is not at `full` stays out of the set, so it is mailed once its beam reads `full`, as the old design did. The proposal's `enters the set when first seen` would drop that case."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer report, discussion round 2

## Changes

All changes are in `_lym/discussion/decision-record.md` unless named otherwise.

- F1: D5's condition is now halted, no `settle:` stamp, and for `beam.halt_chase_min` no driver lock or live arbiter strand.
  A new paragraph makes every unstamped halt D5's. That covers an escalation the arbiter does not admit, D3's fallback hand-back on an unreadable build or a failed hand-over record, a restep or network-failure halt, and a halt with no stop record.
  Each declared wait now names the run state it counts in, and D5 states that none holds a halt off.
  The rationale was rewritten. D9 gained the action for an escalation the drive handed back.
  AC D5 was rewritten as described in the disposition, and the plan-writer note on the wait-by-design check was cut.
  Verified: the only `return shedengine.Awaiting` in production code is `internal/shedadapters/bouncer.go:1721`; `handOver` retracks with `classOf(stop, driveDecision{}, driveFacts{})` at `internal/sheddriver/drive.go:540,548`; Beam-Await holds the run inside its producer and halts by an error stop (`internal/pawlengine/beamawait.go`, `internal/beamcli/land.go:408-409`); a parked row yields, which leaves the run as it was (`internal/loomshed/dependencyawait.go:154`, `internal/shedengine/run.go:513`).
  The raddle approval is a live interactive session (`internal/loomcli/raddleverbs.go:160-200`), so it is counted while the run is running. No producer outcome pins that state, as the fix-claims lens noted.
- F2: D9 now says a severe cover lasts only while the covering stall stands. Once the cover ends, a covered severe stall is chased on its own interval and, under `full`, posted as severe one `beam.halt_chase_min` after that chase. A covered slow stall stays covered.
  D9 also states that the chased keys follow the pause and level-off rules (`internal/dobbyengine/severe.go:193-194,280-297`).
  The Constraints line on precedence gained "while its stall stands". AC D1, D9 gained the D7-then-question row.
- F3: D15 now refuses, from the intake strand, an import into a task and an import outside the listing. The stencil turns a fold refused because its entry is a task into a new note.
  D13's triage line names each note's `issues`. The seen set keeps each mailed note's issue numbers, and a note that gains an issue no mailed note held is re-checked and listed again; a merge of mailed notes lists nothing again.
  D14 promotes a note only when each of its issues was named for it, or for a note merged into it, by the latest lines. AC D13, D14 and D15 gained matching rows.
- F4: D13's watermark became a seen set, seeded on the first pass without mailing. A pass whose login does not read adds nothing to the set.
  The Auto-mode line was updated, and so was the Question ledger in `_lym/discussion/support-log.md`. AC D13 was rewritten.
- F5: D7 now has a gate or verify stall open at its bound and chased on that tick, and says the stall chase runs before the gate-hold notice in a tick (verified at `internal/dobbyengine/loop.go:766,770`). AC D7 gained the one-line row.
- F6: D4's grace sentence now describes the gap between spawn and strand record. Verified that a halted child is never respawned (`internal/battenshed/innerrun.go`, `Call`'s doc comment).
- `_lym/discussion/support-log.md` gained a Round 2 section.
- The review's three notes below the incremental bar (D8's clock start, D10's empty listing, an unrepeated triage line) were not taken, since none sits on lines this round edited.

No test was added or changed; the target is a decision record, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM: D14's promote rule blocks the bundle merge — fixed: D13 and D14 count only issues no mailed note held, and D14 compares against the issues named for the note and the notes merged into it.
- fix-consistency, LOW: "each note is mailed once" against the re-listing — fixed: "mailed as new once".
- fix-consistency, LOW: the stencil had no rule for a fold refused because its entry is a task — fixed: D15 states the stencil turns it into a new note.
- fix-claims, LOW: a relayed escalation needs a parent notice, which a failed render lacks — fixed: D5 says "hands back, relaying its parent notice when it has one", and D9's action reads the relay notice or the escalation record.
- fix-claims, unverified (no severity): the raddle approval's run state — kept; its evidence is in Changes above.
- fix-way-forward, MEDIUM: the same D14 bundle conflict — merged with the fix-consistency finding and fixed there.
- fix-proposal, MEDIUM: the same D14 bundle conflict — merged with the fix-consistency finding and fixed there.
- fix-proposal, LOW: a note seen under `true` would never be mailed once its beam reads `full` — fixed: past the seeding, a note enters the set only once its send succeeds. AC D13 gained the row.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
