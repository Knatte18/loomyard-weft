```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision record's Goal and its `Added after Discussion` entry.

**Decisions**
- **G1 (Goal):** bump the tenter module in `go.mod` to the release that carries `ten:namespaces-probe-replaced-binary`, so a pane start through `Confinement.Argv` is no longer refused during an install.
- **A1 (Added after Discussion, parent, 2026-12-18):** the fix is the tenter bump from v0.10.0 to v0.11.0 "in go.mod and go.sum alone", with "no loomyard code changes". The flipped subtest `AnUnlinkedOrReplacedBinaryStartsWithEveryLayer` stays as the proof on the branch head.

**Changes, and what each traces to**
- **C1:** `go.mod` and `go.sum` bump tenter from v0.10.0 to v0.11.0, with matching h1 and go.mod hashes (`go.mod:9`, `go.sum:7-8`). Traces to G1 and A1.
- **C2:** `internal/fabricengine/broadhostgit_linux_test.go` renames the subtest to `AnUnlinkedOrReplacedBinaryStartsWithEveryLayer`, flips the unlinked-binary assertion to want nil, and updates the file header and an inline comment (diff 002, lines 5-40). Traces to A1, which names this subtest as the proof. The bump also forces it, because under v0.11.0 the old refusal assertion no longer holds.
- **C3:** a new `TestHostGitStartRefusal` in `internal/tenting/hostgit_test.go` (diff 004, lines 18-56). It is forced by C2: it keeps the missing-layer naming check that C2 removed from the broad test. Whether the test economy admits it is outside this lens.
- **C4:** the replaced-binary retry is removed.
  - `StartThroughReplacement` and `replacedBinaryStarts` go from `internal/tenting/missinglayer.go`, along with their file-header line.
  - `runCheck` and `runCheckOnce` are merged in `internal/tenting/tenting.go`, and the package-doc line goes.
  - `startOnce` in `internal/gitexec/runner.go` calls `startShell` directly.

  C4 traces to no decision and nothing forces it. The bump compiles and runs with the retry left in place: it only fires on a missing-layer refusal whose binary changed on disk, and v0.11.0 no longer produces that refusal. No commit carries a `Pattern-Departure:` trailer. A1 rules out loomyard code changes outright.

**Decisions, and the changes that build them**
- **G1:** built by C1.
- **A1:** built by C1 and C2. C3 is a test-only consequence of C2. C4 contradicts A1's "alone" and "no loomyard code changes".

**Findings**

1. **MEDIUM, class `scope`**
   - **Location:** `internal/tenting/missinglayer.go:1-113` (removed `StartThroughReplacement`), `internal/tenting/tenting.go:799-813`, `internal/gitexec/runner.go:189-191`.
   - **Summary:** The diff removes the replaced-binary retry, which is loomyard production code. The answer key's A1 says the fix is the go.mod/go.sum bump alone with no loomyard code changes. Nothing forces the removal and no trailer licenses it; the only justification is commit ee1e3813's dead-code reasoning, and the summary's "adjusts what the bump changes" claim.
   - **Evidence:** `_lym/discussion/decision-record.md:16`; diff 003 lines 5-16; diff 004 lines 57-145; commit ee1e3813c171e5e97305fc0eeead2cb12c606a59 message.
   - **Fix:** either revert C4 so the diff is the bump plus its forced test edits, or have the run's parent rule the dead-code removal into scope with `lym loom decision rule`.

I made no tool calls, used no throwaway repositories, and created none.
