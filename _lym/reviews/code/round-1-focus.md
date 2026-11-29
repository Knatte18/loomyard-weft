---
round: 1
focus:
  - "Real placement child (start_integration_test.go, kwinplace's child, runner and flow code): follow what the detached child does under this test's environment. Settle whether it can reach the desktop, journal, D-Bus session or per-user state and locks of the machine running the test (the file says its PATH reaches no desktop), whether the settled entry the test waits for can only come from the failure the comments and change description name, and whether any production duration is waited out."
  - "Child lifetime in the same test: the test returns once each places entry is settled. Settle whether a detached child can still be running or writing into the hub fixture or temp directory at that point, against t.TempDir cleanup and tmuxkit.Main's leftover-process check, including on the t.Fatalf paths."
  - "Loosened checks: compare the removed tier0 TestStart_HandsEachPlacedWindowToThePlacementChild with its replacement and newStartDeps, assertion by assertion and row by row (pid values per window, the unplaced-window row, warning counts). Settle for each whether an equally strict check on the same behaviour still exists, and whether any commit of the range carries a Loosened-Check trailer for one that does not. For the unplaced-window case, verify that a hand-off there would in fact fail a test."
  - "PATTERN-test-stand-ins and kdekit: read kdekit, its recording and its tests against each rule for something outside the repository. This covers `true` standing in for Konsole, one stand-in per boundary, answers coming only from recordings, whether the source line names what produced every field (the plasma and kwin versions included), and whether the tier3 contract test compares what lym reads from the real thing."
  - "PATTERN-test-isolation and PATTERN-test-speed: check kdekit's imports and TestMain against the testkit rules and enforcement_test.go; check the new test files' tier, build constraint, skips, t.Parallel comment and PATH change (hubforge and git under a PATH holding only git)."
  - "Session refactor: settle whether every production caller of the former PreLaunch and OpenWindow behaves as before, and whether any comment, doc or spec still names the old forms or is now inaccurate."
  - "Docs and inventory: settle whether docs/research/no-fake-other-modules.md or other documents the repository names for this kind of change needed an update in this diff."
  - "Change description (_lym/landing/summary.md): check each claim against the diff, including that behaviour in production is unchanged, what the missing-binary row asserts, the claim about the stand-in inventory, and the Merge danger door and blast radius against every package the diff can break."
---

Seed for round 1.
The decision record is alone and unamended, so the measuring stick is its `## Goal` entry:
drive the real `kwinplace.Spawn` through a recording wrapper in a tier1 test, add a test opener that answers placing true without a real Konsole, and drop the hand-written stand-in.
