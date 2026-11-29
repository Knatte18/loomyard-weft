```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. Map each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone, and the record has no `Added after Discussion` entries.
- **G1:** find why the child does not settle under `next`. The two candidates are the query never seeing the window, or a wait only `next` asks for.
- **G2:** give the child a bound when it gives up.
- **G3:** log a reason when it gives up, so the trace says why a window was left unplaced.

**Per change:**
- **C1: absent bound on the parent wait.** This covers `defaultParentAbsentWait` and the `parentAbsentWait` field at `flow.go:27,79,96`, plus `absentDeadline` and the `!found` branch with the capped sleep at `parentwait.go:33,48-54`. It traces to G1 (it fixes the cause it found, the wait only `next` asks for) and to G2.
- **C2: `awaitParent` returns why it gave up.** The `error` return replaces `bool` at `parentwait.go:24,37-51`, with a reason per exit. It traces to G3.
- **C3: logging and give-up handling in `placeWindow`.** The Info line on waiting, the Warn line with the reason on giving up, and `parentDeadline = f.now()` with the guard at `flow.go:164-174`. The log lines trace to G3. The deadline move traces to G2, because a wait that gives up does not start again.
- **C4: package doc at `doc.go:32-34`.** Forced by C1 and C3: the doc describes the parent wait these change.
- **C5: tests in `flow_test.go`.** The new harness field and the four new or renamed tests are forced by C1, C2 and C3.
- **C6: commit 9745f14a6, comment unwrapping.** Forced: it reformats comments C1 and C3 wrote.

**Per decision:**
- **G1:** built by C1. The diagnosis itself is in the commit message and `_lym/landing/summary.md`. The other candidate, a query that never matches the window, is ruled out there by the trace evidence and needs no code change.
- **G2:** built by C1 and by C3's deadline move.
- **G3:** built by C2 and C3. The other ways a placement gives up already return errors, and the `place-window` caller logs them at `internal/reedcli/placewindowchild.go:113-114`, so the goal asks for no new code there.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Tool calls: none. My context already held everything this lens needed.
