---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed PATTERN.md clause pushes the entry line past the 280-character cap that TestOverview_RealFilePassesCheck enforces, so the line was reworded and shortened. The `lym report landed` sentence states current behaviour (it reads the local tags), since F2 is not settled."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed second line says the tags are dropped and the store repacked once a day. After F5 a store can be compacted twice in a day, so the comment says a daily compaction does it."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`pattern/PATTERN-pair-remote.md`, `PATTERN.md`): the rule now forbids deleting an `archive/` tag on origin, and lets only `housekeeping.go` delete a local one that is past retention and that origin holds at the same commit.
  The index line ends "only housekeeping expires local archive tags"; the retention and origin conditions are in the background file.
- **F5** (`internal/fabricengine/housekeeping.go`, `internal/fabriccore/housekeeping.go`, `pattern/PATTERN-fabric-boundary.md`): the stamp has a `pruned` time written only by a successful full gc, and a removal with no other pair live runs the full gc once that time is a day old.
- **F6** (`internal/fabricengine/broadflows_test.go`): the `DiscardsAnUnlandedTaskBranchUnderAnArchiveTag` subtest, which removes with no in-flight probe, asserts that an expired tag origin holds is dropped, that the full gc wrote a commit graph, and that both stores pass `git fsck --connectivity-only`.
  Red-checked in tier 1:
  with `--auto` added to the full gc's arguments it failed on the commit-graph assertion;
  with the `dropExpiredArchiveTags` call removed it failed on the dropped-tag assertion.
  Neither break makes `git fsck` fail, so those two assertions are not red-checked.
- **F7** (`_lym/landing/summary.md`): blast radius is `hub`. The description also states the F5 and F9 behaviour and the new test assertions. `lym loom validate-description` passed.
- **F8** (`internal/fabricengine/remove.go`): the doc comment describes the compaction.
- **F9** (`internal/fabricengine/config.go`, `template.yaml`): the retention is kept between 1 and 36500 days.
- **F10** (`internal/fabricengine/remoteleftover.go` and the callers of `remoteTagsUnder`): housekeeping reads origin's tags with a 30-second deadline, and the other callers pass 0.
  git's runner retries a stalled remote command once, so a stalled read can take two bounded attempts.

`lym gate test --tier 1` over `internal/fabricengine`, `internal/fabriccore`, `internal/pattern` and `internal/configreg`: 2254 passed, 0 failed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, "rescues refusals" in the `PATTERN.md` line: fixed, "rescues refused branches" restored.
- fix-consistency, LOW, the same line lost "background": fixed.
- fix-consistency, LOW, `housekeeping.go` header says tags expire once a day: fixed.
- fix-proposal, MEDIUM, the `PATTERN.md` line names no actor for the local expiry: fixed.
- fix-proposal, LOW, the line lost "background": fixed (same as above).
- fix-affected-set, LOW, `housekeeping.go` header: fixed (same as above).

## Disputed

## Deferred

## Rulings
