---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed rule that a provider file outside the closed list fails the save would refuse every recording, since Claude Code writes `.claude.json` into the config directory (`internal/shuttleengine/claudeengine/accountenv.go:24`) and the operator's other live sessions write registry entries and transcripts there during a tier3 run (`claudeengine/resume.go:303-326`). Files outside the bound are left out instead, and a replay that needs one fails D6's replay check before the save. The registry entry is selected by the session id its content holds, not by its file name, since entries are named by pid (`resume.go:32`)."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed definition, an index that differs from HEAD's tree at session end, refuses `conflict-resolved`, whose session runs during a merge and leaves the merge's unmerged index as it found it (D6: it neither stages nor commits). The index change is defined as an index that differs both from its state at session start and from HEAD's tree."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Round 1 fixer report — discussion

F18 and F19 are `decision`-class and sit with the parent; no ruling on either reached this round.

## Changes

All in `_lym/discussion/decision-record.md` unless named otherwise.

- F1: D2 drops the "no bare `lym`" claim and names the edit-record and batching-nudge hooks, when they are installed,
  and that each replayed command reaches the `lym` first on the spawn's `PATH`.
  D5 sets that `PATH` and states what the exemption lets through.
  A `tier1` criterion pins that a replayed after-edit hook runs the world's `lym`.
- F2: D3 adds a runner run-id source beside `shuttleengine.Runner.SetClock`.
  An unset source keeps `newRunID`, and the recorder records the minted run id as a placeholder.
  D4 lists the run id among the placeholders.
- F3: D6's `fixer-fixed` commits its edit as one single-parent commit before writing its report.
  D7 gives the culprit fixer row the scenario's gate file and broken content, and gives the spent culprit rows that scenario's gate.
  The bisect row keeps `fail.txt`, and D7 says what it still pins (option two of the fix).
- F4 (fixed differently, see frontmatter): D3 bounds the provider files the recorder takes,
  leaves every other file out, and binds the config-directory path as a placeholder.
  The Constraints replace stripping with a refusal at save, and name what the refusal checks.
- F5: D4 and D7 put recording-backed tests in files compiled only on the recordings' OS,
  and D7 states the move's bound on other OSes. The Constraints add the PATTERN-test-speed rule.
- F6: D2 replays the Stop command whole (`creelStopHookCommand`), bounds its delivery step by the flag file,
  and skips only creel's mail hook and idle waiter. The criterion is reworded as the fix gives.
- F7 (fixed differently, see frontmatter): D2 leaves the run directory and the git directory out of the root comparison,
  and defines an index change against both the index at session start and HEAD's tree.
- F8: D2 states the snapshot points, each effect's position, and the bound on collapsed and restored writes.
- F9: D4 names the derived forms and the rule that derives each one.
  The project-directory rule is the engine's own, exposed through `internal/shuttleengines` (D3).
  The kit's `tier0` test pins that rule against each recording.
- F10: D3 passes the runner's clock to `requireReadyAgentPane` and `playInputsSent` in place of `inputSleep`.
  D4's sleeps include those sleeps, and its bound limits the time base to hook stamps.
- F11: D5 states the spawn's environment.
  D3 adds the stamp-time variable to `claudeengine.ScrubbedEnv`, restates the variable's bound,
  and adds a Scope Out exception for that entry.
- F12: D5's `tier0` test runs the hook payload readers. The events-file reading stays in the `tier1` replays.
  Both criteria are matched to that.
- F13: D6 adds a `fix-review-rejected` scenario recorded in `internal/landingshed`.
  D7 names the rows that reach the fix review, and sets their review rounds at 1 so the rejection halts. Scope and the criterion follow.
- F14: D7 keeps a counting, hook-running wrapper on the spent rows,
  states that they pin the spent end, and names `internal/landingshed/fixerrun_test.go` as where the no-report end stays pinned.
- F15: D7 takes each moved row's model choice and turn limit from the scenario definition. D6's definition fixes the turn limit.
- F16: D8 adds the "Something outside the repository" section's bullet changes.
- F17: D6 names a real `fabricengine.Fabric` over a `hubforge` hub as the `mergeresolve` recording's merge surface.
  D5 moves each scenario's replay into the issuing module's `tier1` tests, which build the spec from real code.
  The third Open risks line becomes the checked result. Scope and the D1/D2/D4 criterion follow.
- F20: D3's Bound states the capture step's settings difference.
- `_lym/discussion/support-log.md`: a Round 1 section, and Q2 and Q6 of the ledger matched to the record.

## Self-check

- fix-proposal, BLOCKING: the F7 index definition refuses `conflict-resolved`. Fixed: the definition now compares with the index at session start too.
- fix-proposal, MEDIUM; fix-claims, LOW; fix-consistency, MEDIUM (merged): `ACulpritLeaderWithNoAttemptLeftStopsWithNoFixer` runs no session.
  Fixed: D7 runs it over the world with no recording.
- fix-proposal, MEDIUM; fix-claims, MEDIUM (merged): "no config skips the fix review" is false (the caps gate it),
  and an approving world turns the stop row into a landing.
  Fixed: the claim names the caps. The scenario becomes `fix-review-rejected`, and the rows' review rounds are set at 1 so they keep a halt with nothing landed.
- fix-proposal, MEDIUM: the input sleeps sit in free functions with no runner.
  Fixed: D3 passes the clock to `requireReadyAgentPane` and `playInputsSent`.
- fix-proposal, LOW; fix-claims, MEDIUM (merged): the registry entry is not named by session id.
  Fixed: D3 selects it by the session id its content holds.
- fix-way-forward, MEDIUM: failing the save on any file outside the bound makes recording impossible.
  Fixed: other files are left out, and a replay that needs one fails the replay check. The closed list starts empty.
- fix-way-forward, LOW: no secret detector, and a recurring secret has no way out.
  Fixed: the Constraints name the detector, which checks for credentials-file content and account environment values.
  A recurring secret is fixed in the fixture or the bindings.
- fix-claims, LOW: the interrupt reader reads at every turn start. Fixed: D4's bound is reworded and names no scenario with an interrupted turn.
- fix-consistency, MEDIUM: rows that reach a fixer turn through the default seats have no world.
  Fixed: D7 runs them over `fixer-spent`, naming `AFailedBatchGateLeavesTheWorktreeOnItsUnmovedBranch`.
- fix-consistency, LOW: non-culprit spent rows get no gate fixture. Fixed: D7 gives them the scenario's gate.
- fix-consistency, LOW: the new runner seams and the scrub entry have no criterion. Fixed: a D3 `tier0` criterion is added.
- fix-consistency, LOW: the project-directory rule's export is not listed. Fixed: D3 names it.
- fix-consistency, LOW: `failingGate` and `culprit` are closures that cannot span two files.
  Fixed: D7 makes them package-level helpers.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
