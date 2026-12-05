---
dispositions:
  - id: F14
    disposition: fixed-differently
    reason: "Made every change the fix names, and also retitled D9 and deleted D2's `darn-from-triage` sentence about the triage agent failing a batch. The fix kept D9's heading, but the heading said 'triage is the new one', which contradicts the parent's added entry. The D9 rationale now gives only the seating, with no bound, since the table moves no call."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed-differently
    reason: "Made every dobby hold the flush, and added the acceptance row, as proposed. The site reads `beam.orch_wake_batched` from the `beam.yaml` of the run's parent beam worktree, not through dobbyengine's per-task lookup. That lookup (`internal/dobbyengine/tasksetting.go`, TaskSettingChain) reads a board entry's run_settings and serves the per-task keys TaskSettingKeys lists. D1 makes the new keys per-worktree keys that no run_settings sets, so that lookup is the wrong reader."
  - id: F17
    disposition: fixed
---

# Round 2 fixer-report — decision record

## Changes

- **F14** (fixed differently): reconciled the body with the parent's added entry "F10 (1): D9's triage agent is out of scope".
  - D9 keeps its seating table. Its triage row now seats the orch on the `[dobby triage]` line. The release-order qualifier is gone.
  - Deleted the paragraphs on the agent's start, record and guard, and its glossary lines. The rationale is cut to the seating.
  - D9's heading now reads "Calls that need no orch context go to the cold one-shot agents; the rest stay with the orch".
  - D2: deleted the `triage-agent` row and the `darn-from-triage` sentence about a batch the triage agent fails.
  - D1: the `lym-settle` row reads "(D3, D4, D5)". Deleted the sentence that scoped the triage agent's events.
  - Deleted the following:
    - the three triage Constraints, and `triage-agent` in PATTERN-stencil-ownership;
    - the D9 Auto-mode line;
    - Open risks bullets 1, 2 and 5;
    - both D9 acceptance bullets and the glossary Review bullet;
    - the intake-agent Note.
  - The D1 acceptance bullet now lists two landings and two `lym-settle` events.
  - Added the bullet "Review: D9: `contracts/orchrole/role-autonomy.md` seats the calls". The doc bullet now names D1 alone.
  - Scope Out now lists the triage agent, which task `full-triage-agent` builds.
- **F15** (fixed): D4 now says that the Bouncer escalates the open-BLOCKING round at the hard cap with cause `budget` (`settleUndecided`). The grant, the arbiter's continue and the widened in-scope check now apply to any cause.
  - The `--in-scope` Constraint and the D3 and D4 acceptance bullets now name a cause-`budget` escalation at the hard cap with a grant.
  - The fix's unverified fact holds: the Bouncer's `atHardCap` (`internal/shedadapters/bouncer.go:1413`) is the loom review loop's cap reader. D4 names it.
  - The driver-rule bullet's clause "the circling continue at the old cap passes" stays, since it is accurate under a grant.
- **F16** (fixed differently, see the reason above): every dobby holds the flush whatever its own level, and sends nothing while none of its batched events is unreported.
  - The `orch-wake` row is asked at the run's level. The site reads the key from the parent beam worktree's `beam.yaml`.
  - The D1 acceptance bullet adds a run at `full` through `run_settings` under a dobby at `halts`.
- **F17** (fixed): D3 splits the closing verb below the hard cap.
  - `continue --in-scope` closes a ruling that leaves fixer work.
  - `accept` closes a ruling that leaves none, when no BLOCKING finding is open and the gate is green.
  - A new hand-on case covers a ruling that leaves no fixer work over an open BLOCKING finding or a red gate (`accept-held`).
  - The D3 acceptance and arbiter-stencil Review bullets name both verbs.
- **Self-check fixes**, to D4:
  - A grant opens the continue whatever `internal/arbiterstop/budget.go`'s spent-continue rule says, and that ruling is listed among the grant's readers.
  - The awaits-operator mark is no longer listed as a reader. The driver's fact and the arbiter's eligibility read the grant over the mark, which was recorded at the old cap.
- **The parent's added entry** "Notes full autonomy skips, and who keeps the overview", which arrived mid-round, is now in the body:
  - new D10: the skip flag, triage at `full` covering enhancement and feature notes, and the orch's overview;
  - Scope In now covers D1 to D10;
  - D9's triage row points at D10;
  - a D10 Tier 0 acceptance bullet.
  - I told the parent once (creel #5872).
- I wrapped every line I added that went past 120 characters.

## Self-check

- fix-proposal, BLOCKING, an earlier budget continue closes the granted continue (`arbiterstop/budget.go:57`): fixed.
- fix-proposal and fix-way-forward (merged), MEDIUM, the awaits-operator mark is written before the grant: fixed.
- fix-consistency, MEDIUM, the operator's added entry (skip flag, triage note types) is not in the body: fixed (D10).
- fix-claims: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None. The parent's added entry is not a ruling on a decision-class finding of this review, so the Changes section records it.
