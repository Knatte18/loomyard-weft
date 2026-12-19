```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board-entry goal points and the `Added after Discussion` entry it builds (code-scope lens).

**Decisions**
- **G1:** widen PATTERN-gitrepo-client-boundary so a first push's tracking-ref and upstream-config writes may run in process, under git's ref lock protocol (Goal ¶1 and Scope ¶1).
- **G2:** record that pattern change in the decision record (Scope ¶1).
- **G3:** measure a pair add's git processes before and after, and land only if the writes keep git's own lock and reflog behaviour (Scope ¶2).
- **A1:** `Added after Discussion` (answerer, 2026-12-19), "Git-dir ref and upstream-config writes may run in process under git's lock files". It sets the widening's wording, covering "a push's remote-tracking ref and a branch's new upstream section". It names commit ed60ca784 for PATTERN.md and the background. For the measurement it reuses the before figure of 37 and has the writer run only call (b) on the worktree HEAD, count the code-side git processes "of the first Add", and say the before figure was reused.

**Changes and what they trace to**
- **C1:** in-process tracking-ref write (`trackingwrites.go` `updateTrackingRefInProcess`, `lockedRefValue`, `appendReflogEntry`, `refWriteSettingsInProcess`, identity helpers; the `moveTrackingRef` hook in `pushdestination.go:154`). Traces to G1 and A1. A1's wording, "a push's remote-tracking ref", covers every recorded move, not only a first push's, and `UpdateRemoteBranchLeasedUnderHeldLocks` (`ownbranch.go:253`) is included.
- **C2:** in-process upstream section (`trackingwrites.go` `setUpstreamInProcess`, `plainConfigWord`, `mayHoldBranchSection`; the `SetBranchUpstream` hook in `refwrites.go:150`; `recordPush` now calls `SetBranchUpstream` at `pushdestination.go:128`). Traces to G1 and A1. The other caller, fabric's seed (`internal/fabricengine/destroy.go:1929`), now takes the in-process path too. A1's "a branch's new upstream section" covers it.
- **C3:** PATTERN.md index line and `pattern/PATTERN-gitrepo-client-boundary.md` bullets. Traces to G1 and A1, and lands in ed60ca784 as A1 states. The index text matches A1's widening, with "same bytes, under git's lock file".
- **C4:** doc comments in `internal/gitrepo/doc.go`, `pushdestination.go` (file header and `moveTrackingRef`) and `refwrites.go` (`SetBranchUpstream`). Forced by C1, C2 and C3.
- **C5:** `cmd/lym/gitrepoboundary_test.go` drops `recordPush`. Forced by C2: `recordPush`'s body no longer calls a runner directly, as `pushdestination.go:115-130` shows.
- **C6:** `docs/research/README.md` index outcome and the `git-call-census.md` preamble. Forced by PATTERN-research-preamble, since the change acts on the census's unproposed `update-ref -m "update by push"` call.
- **C7:** test assertions in `push_test.go` (the PushRebaseFree first-push step: config bytes, reflog entry, no lock left) and `push_destination_integration_test.go` (a held lock leaves the ref and the lock in place). Traces to G3's "keep git's own lock and reflog behaviour".

**Decisions and the changes that build them**
- **G1:** C1, C2 and C3.
- **G2:** none in the diff. The record's A1 entry carries it, and `_lym/discussion` is not a review subject, so this is no finding.
- **G3:** the lock and reflog half is built by C1's lock protocol and checked by C7. The measurement half is in `_lym/landing/summary.md` `## Measured` (31 after, 37 before reused), not in the diff; see F1.
- **A1:** C1, C2 and C3, plus the summary's reused-before statement (summary.md:44).

**Findings**

**F1.** Severity: LOW. Class: decision. Location: `_lym/landing/summary.md:42-47`.
- **Summary:** A1 orders a count of the code-side git processes "of the first Add". The summary instead reports 31 for a different add, the one with the two pushes. It states that the test's first Add makes no push and ran 19.
- **Why it matters:** the before/after comparison against 37 holds only if 37 was measured on that same add. The summary asserts this ("The earlier change reported 37 for the same add") with no source, so the parent has to confirm the substitution satisfies A1's measurement order.
- **Evidence:** decision-record.md:23 ("count the code-side git processes of the first Add"); summary.md:42-47.

No change traces to no decision, and no commit carries a `Pattern-Departure:` trailer (`git log` over the range, read in the inherited context).

Tool calls: none. I created no throwaway repository.
