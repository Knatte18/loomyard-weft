---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "D3 is kept under its number, rewritten as the decision that second clones stay built per test with the five single-use sites listed, in place of dropping D3 and stating that in D4, so the D4 to D9 references in the review and support log stay valid and the rule is stated once. Every other part of the drop was made: the Goal and Scope no longer name a second clone, the D3 criterion, the second-clone half of D9's doc update and the second-clone Constraint sentence and fact are gone."
  - id: F3
    disposition: fixed-differently
    reason: "The fix applies only if F2 keeps D3's second-clone template. F2 dropped it, so the copy paragraph and its catch-up step no longer exist, and no second board is brought to a tip."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed retaking of the before run after a catch-up cannot be carried out: after a catch-up the part's tree holds its own change, and a run of the new base without it needs a second checkout, which the gate offers no flag for. D7 instead takes both runs on one base, the after run before the part's next catch-up, and a catch-up between the runs has the part name the landings it brought in so the parent judges the fall. The Open risks line rests on that rule."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sum bound alone still passes a package with no fall when its named per-test builds reach the target. D7 and its criterion add a floor: the measured fall alone reaches half the target."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed sentence says the mark in the shape's name names the fixture in failures, but a registration's failures cite its Key (internal/hubforge/template.go:238). D2 instead states what the mark in the name does: CopyHub and SharedHub refuse a one-repository shape through shapeRegistration (template.go:98-100) and never hand back the two-origin template. The criterion's 'each copy gets its own template' and Q3's 'part of the template key' were dropped as proposed, and the now unasserted two-origin registration beside the row was dropped too."
  - id: F9
    disposition: fixed-differently
    reason: "The proposed rationale says the copies sit in one helper, but internal/fabricengine/broadreconcile_test.go:349 also calls hubforge.CopyHub directly. D8 names both copy sites. The provenance clause about fork counts is replaced by the step that settles the count: the builder-cap test prints it only over the cap (internal/testkit/scankit/buildercalls.go:90-99), so part 1 reads it from a run with the cap lowered to 1."
  - id: F10
    disposition: fixed-differently
    reason: "The proposed example reason, that internal/boardengine and internal/fabriccli share no hub shape with parts 2 and 3, is false: the support log's Turn 1 lists the skipped-push beam pair in fabriccli, pairteardown, battencli and beamcli. D6 instead gives the reason that each part moves at most two git-heavy packages, so a part stays reviewable as one and a missed target points at two packages at most. The filer wording was changed as proposed."
---

# Round 1 fixer-report — discussion

## Changes

All changes are in `_lym/discussion/decision-record.md` and `_lym/discussion/support-log.md`.

- F1: D9 has part 1 update the study's preamble `outcome` and its index entry, keeping `status: open`, with the packages part 1 moved; parts 2 and 3 extend it; part 4 sets `acted-on`. D6's part list carries the update in every part, and the second D9 criterion checks each part.
- F2 (fixed differently): D3 is now "Second clones stay built per test", listing the five sites. The Goal, Scope, D1, D9, Constraints and acceptance criteria no longer name a second-clone template. Support log Q3 and Turn 2 are marked as changed.
- F3 (fixed differently): resolved by F2.
- F4: D7 names `lym gate test --tier 2 --no-carry <the part's packages>`, and the `measured` sentence says it shows the gate did not carry an earlier green pass. The D7 criterion and the D2 `internal/battencli` criterion both name the command.
- F5 (fixed differently): both runs are taken on one base, and a catch-up between them goes to the parent. The Open risks line, the D7 criterion, the D2 `internal/battencli` criterion and support log Q6 follow.
- F6 (fixed differently): a miss is bounded by the sum rule plus a floor of half the target from the measured fall alone, in D7 and its criterion.
- F7: the push-refspec Constraint fact carries the observed result under git 2.53.0, which I confirmed by reading `.scratch/pushrefspec/origin.git`'s refs (`refs/heads/main board-amended`, no `refs/lym/`). The D1, D2 criterion asserts that origin's `refs/heads/main` stays at the code commit.
- F8 (fixed differently): D2 says the slot is keyed by `Key` and what the mark in the name does. "each copy gets its own template" and the two-origin twin are dropped from the criterion, and "part of the template key" from Q3.
- F9 (fixed differently): D8's rationale names both copy sites and how part 1 reads the count.
- F10 (fixed differently): D6 says "The record splits the work into four parts" and gives part 4's reason.
- The support log gains a Round 1 entry under Review rounds.
- Gate finding `decision-not-in-acceptance` (D3 named in no criterion): added a `D3 Review` criterion that no registration this task adds holds a second clone, and that each site D3 lists still calls `hubforge.CloneSecond` in its own test.

No test was added or changed, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM, D7 "ahead of the part's first change" contradicts retaking the before run: fixed (D7 rewritten, one base for both runs).
- fix-consistency, MEDIUM, D2 `internal/battencli` criterion has no base rule: fixed ("on one base as D7 names").
- fix-consistency, MEDIUM, D6 cites a rejection the support log does not hold: fixed (the reason is now stated directly); merged with fix-claims 2.
- fix-consistency, LOW, the D1, D2 criterion's two-origin twin asserts nothing: fixed (dropped).
- fix-consistency, LOW, support log Q6 stale: fixed.
- fix-consistency, LOW, support log Turn 2 stale: fixed (marked as changed in round 1).
- fix-claims, MEDIUM, D8 says copies sit in one helper, but `broadreconcile_test.go:349` copies directly: fixed (both sites named).
- fix-claims, MEDIUM, D6 support-log citation: fixed, merged with fix-consistency 3.
- fix-proposal, MEDIUM, F6's sum bound still passes a package with no fall: fixed (half-target floor on the measured fall).
- fix-proposal, MEDIUM, F5's retaken before run cannot be carried out: fixed, merged with fix-way-forward 1.
- fix-proposal, LOW, D2's "names the fixture in failures" is near empty for registrations: fixed (D2 states the refusal the mark enables).
- fix-way-forward, MEDIUM, D7's retaken before run needs a second checkout: fixed (one base for both runs, a catch-up between them goes to the parent).
- fix-way-forward, MEDIUM, the builder-cap test prints no count at or under the cap: fixed (D8 has part 1 read it from a run with the cap lowered to 1).

## Disputed

None.

## Deferred

None.

## Rulings

None.
