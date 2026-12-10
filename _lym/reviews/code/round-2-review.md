---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: Both hook-delivered-pointer tests call withSkills, end the skills turn before the pointer step and assert the skills load; each row fails if the mark comparison in hookDelivered breaks.
  - id: F2
    status: open
    answer: The record's Rulings section holds rulings arbiter-r1-e5befa and parent-61f304 that keep the code, but the review step lists no added entry, so the strict rule for a held finding keeps it open.
  - id: F3
    status: resolved
    answer: Both stencil comments now say the skills load in their own turn and that after a compaction the session-start hook may deliver the pointer before it, which agrees with doc.go's reload-sequence section.
findings:
  - id: F2
    carries: F2
    severity: LOW
    class: decision
    location: internal/orchengine/watcher.go#settleSkillTurn
    summary: The goal asks lym to verify the reply `ok` followed by the skill names in order, but the reused ClassifySkillLoad check reads only the Skill calls and their results; rulings arbiter-r1-e5befa and parent-61f304 in the record already accept this, but no listed added entry closes the held finding.
    fix: "Leave the code in place and defer to the run's parent, who chooses one of two: accept the shared per-skill check as meeting the goal's 'as it does for other agents', as rulings arbiter-r1-e5befa and parent-61f304 already state, or record a reply-text check as new work covering every agent's load turn, outside this diff. No change to the target is needed for the first choice."
---

### [LOW] Load-turn reply text is not verified (carried F2, settled by rulings)

**Location:** `internal/orchengine/watcher.go#settleSkillTurn`

**Issue:** The goal asks for the reply `ok` followed by the skill names in order.
`settleSkillTurn` classifies the turn with `ClassifySkillLoad`, which reads each Skill call and its result and never the reply text.
The record's `## Rulings` holds an arbiter ruling and a parent ruling that keep this as it stands.
The review step lists no added entry, and the format resolves a held finding only by quoting one, so the finding stays open at LOW for the parent to close.

## Focus answers

**Focus 1: the hook-delivered-pointer tests.**
Both tests now drive the production order after a compaction.
`TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped` (`internal/orchengine/watcher_test.go:1616`) and `TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped` (`internal/orchengine/watcher_compact_test.go:571`) call `withSkills`, so `w.skills` holds two skills.
Each test writes the resume mark before the boundary lands, ticks the plugins step, then ends the skills turn with `endTurn("skills loaded")`.
That ending runs `settleSkillTurn`, which advances to the pointer step, and `typeReloadStep` calls `hookDelivered` (`internal/orchengine/watcher.go:1319`).
Breaking `hookDelivered` fails them:
- Always false: the skip rows type the pointer and stay resuming, which fails the `wantCalls` comparison and the idle check.
- Always true: the typed rows never type the pointer, which fails `wantCalls` in the watcher test and the pointer count in the compact test.
- Text comparison dropped: the "a mark with other text" row fails.
- `PointerMarkSince` comparison dropped: the "older than the previous baseline" row fails in both tests.
I did not mutate the code; this follows from reading the rows against `hookDelivered`.
`lym gate test ./internal/orchengine` passed: 429 tests, 0 failed.

**Focus 2: the stencil comments against doc.go.**
`contracts/orchrole/orch-role.md:10-11` and `contracts/stencils/orch/orch-template-reload.md:3-4` say the skills load in their own turn, and that after a compaction the hook may deliver the pointer before that turn.
`internal/orchengine/doc.go`'s reload-sequence section orders the steps as plugins, skills with an optional retry, then the pointer.
It also says the pointer step injects nothing when a mark carries the pending pointer.
That covers the case: the hook delivers the pointer when the session starts, before the skills turn is typed, and the pointer step later finds the mark.
The three texts agree.

## Notes outside the findings

The incremental round's rules allow only BLOCKING findings on changed hunks.
This item is neither, so it is recorded here rather than as a finding.
`_lym/landing/summary.md:42` says the two hook-delivered-pointer tests "drop their skill list".
After the F1 fix both tests call `withSkills` and assert the skills load, so that sentence is stale and should say they keep a skill list and run the skills turn before the pointer step.
