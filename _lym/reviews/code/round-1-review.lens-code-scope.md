```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it.

**Decisions**
- **G1 (Goal, Idea):** find the `internal/githubclient` test that flaked and find the cause of the flake.
  - Built by the commit message and the Root-Cause trailer of `e82c09100`, which name `TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease` and its 50 ms post-release window. Their prose sits outside the diff, so this is evidence only.
  - No code change is needed for this point.
- **G2 (Goal, Idea):** fix the flake. Built by C1, C2, C3 and C5.
- **A1 (Added after Discussion, parent):** rewrite the test with the gate's `Now` clock seam, a one-hour client timeout and a recording inner transport that checks each request's exact deadline. Production code stays unchanged. Built by C1, C2, C3 and C5.
  - The diff touches only `internal/githubclient/githubclient_test.go`, so the "production code unchanged" part holds.

**Changes**
- **C1:** removes `pauseHoldDuration`, `liftAfterHold`, `budget` and every real `time.Sleep`. Adds `heldFor = time.Minute`, `transportTimeout = time.Hour`, `clockStart`/`clockMoved`, `env.release` and the gate's `Now` (`githubclient_test.go:649-652`, `693-699`, `710-715`). Traces to A1 and G2.
- **C2:** adds the `roundTripFunc` type and the `recordDeadline` inner transport passed as `authRT.transport`, and records `sent` and `callerDeadline` (`githubclient_test.go:629-632`, `723-727`, `735`, `740`, `744-751`). Traces to A1.
- **C3:** the first subtest becomes "a call whose deadline passed during the hold goes out with it moved by the hold". It waits on `e.caller.Done()` before release and asserts `sent == callerDeadline + heldFor` exactly (`githubclient_test.go:756-767`). Traces to A1 and G2.
- **C4:** new subtest "a held call's client timeout runs from the release" (`githubclient_test.go:769-777`), plus the zero-`callerTimeout`-means-no-deadline branch in `run` (`729-732`). This is forced by C1: the client-timeout-from-release rule was carried implicitly by the 50 ms `budget`, which C1 removes. Without this subtest the rule would lose its check.
- **C5:** the unheld and admitted-before-pause subtests now assert success plus `sent == callerDeadline` instead of `DeadlineExceeded` after a real sleep (`githubclient_test.go:779-799`). Traces to A1, which asks for an exact deadline check, and to G2, since it removes real sleeps.
- **C6:** the cancel subtests switch from `setLive(false)` to `e.release()` and from 10 s to a one-minute caller timeout. `blockUntilGone` is inlined (`githubclient_test.go:801-820`). This is forced by C1: `release` drives the `Now` seam the held path now reads.
- **C7:** removes the subtest "cancelled after its own deadline passed during the hold waits for the moved deadline" and folds it into C3. This is forced by C1, because waiting out a moved deadline needs a real sleep within a short window, which C1 removes. The commit message of `e82c09100` explains the fold.
- **C8:** rewrites the test's doc comment and `run`'s comment to match C1 through C7 (`githubclient_test.go:634-642`, `658`, `666`, `671-672`). Forced by C1 through C7.

**Findings**

None. Every change traces to G2 or A1, or is forced by a traced change. Every decision is built by at least one change.

No tool calls made.
