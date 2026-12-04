```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I trace the diff's changes to the board entry's goal points.

**Decisions** (decision record alone, so these are the board entry's goal points under `## Goal`; the record has no `Added after Discussion` entries):
- G1: Make `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` stop failing on the refused `libicu-dev` install (the Seen section).
- G2 (Idea): once `farm-test-apt-lock-denied` lands, run the test again. If it still fails, give the root-mode test farm a stand-in package tool (`-test-apt-get`) or a dpkg status that already holds the packages.

**Changes → decision**
- C1: `startRootFarm` passes `-test-apt-get` with `farmkit.AptStandIn`, and its doc comment says why (002 diff, lines 9–18). Traces to G2 (the `-test-apt-get` branch) and G1.
- C2: the test's doc comment gains "The farm provisions with a stand-in for apt-get…" (002 diff, line 26). Forced by C1, since it documents the changed setup.
- C3: the stand-in moves from `farmserve`'s tests into the new `internal/testkit/farmkit/apt.go` as `AptStandIn`, and the package doc gains a line (003 diff). Forced by C1: `gatecli` cannot reach a `_test.go` helper of `farmserve`. PATTERN-test-isolation's Testkit rule, which keeps support shared by two or more packages in one kit and never duplicated, and PATTERN-test-stand-ins' "one stand-in per boundary" both require the move over a copy.
- C4: `farmserve`'s callers switch to `farmkit.AptStandIn`, and the file header and log-line comment are reworded (001 diff). Forced by C3.

**Decision → changes**
- G1: C1 (with C2–C4 supporting).
- G2: C1. The diff takes the stand-in alternative, and the summary records why it chose that over a dpkg status. The precondition holds: the merge base `17db0a450` is "farm: a non-root server installs no package unless told its tool", the landed task. The summary says the root mode still defaults to `apt-get`, so the test still failed after that task (`serve.go:176-177`, `opts.AptGet == "" && !opts.NonRoot`).

**Findings:** none. Every change traces to G2 or is forced by C1, and both goal points are built. No production code changes, so nothing outside the entry's scope.

Tool calls: none. I made none, and created no throwaway repository.
