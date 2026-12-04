```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to the board entry's goal points.

**Decisions.** The record has a decision record only, and no `Added after Discussion` entries. These goal points come from the board entry's `## Goal`, in the `## Idea` section:
- G1: the test lists issue #5.
- G2: it records #5 on a hubforge board.
- G3: it sees #5 filtered out.
- G4: it checks #5's verdict against the token's login.

**Per change:**
- C1, the `realPinnedIssue` constant, the `TokenLogin` read and the `ReadIssue(#5)` precondition (`internal/beamcli/dobbyintake_realgithub_test.go:28-55`): traces to G1 and G4.
- C2, the first listing holds `wantPinned` and leaves PR #2 out (`dobbyintake_realgithub_test.go:58-70`): traces to G1 and G4. The PR #2 check was already in the old test and stays.
- C3, `LoadConfig` on `h.BoardDir()` plus `ImportIssue` of #5 (`dobbyintake_realgithub_test.go:72-84`): traces to G2.
- C4, the second listing equals the first less #5 (`dobbyintake_realgithub_test.go:86-93`): traces to G3.
- C5, the `authoredByOther` helper (`dobbyintake_realgithub_test.go:96-104`): traces to G4.
- C6, the rewritten doc comments on `realIssuesOrigin`, `realOpenPull` and `TestUnrecordedOpenIssuesOf_RealGitHub` (`dobbyintake_realgithub_test.go:20-36`): forced. The old text said the repository holds no open issue, which the board entry's "The pinned issue" section makes stale.
- C7, the comment on the `hubissues` constants block (`internal/hubissues/hubissues_realgithub_test.go:22`): forced by the same fact. The old comment said "no issue".

**Per decision:**
- G1: C1, C2.
- G2: C3.
- G3: C4.
- G4: C1, C2, C5.

**Findings:** none from this lens. Every change traces to a goal point or is a doc edit that a traced change forces. Every goal point has a change that builds it in the diff. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Outside this lens: the handler's tier4 run with a token fails at `ImportIssue` because #5 has no type label the board knows. G2 and G3 are therefore written but not reached at runtime; that belongs to the code-correctness lens.

Tool calls: none. I created no throwaway repositories.
