```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in diff `6eadb4a3..HEAD` to the goal points of the decision record.

**Decisions.** The record has no `Added after Discussion` entries, so the goal's four sections are the only decisions.
- G1: a failed farm checkout deletes a tree store that a granted sibling run relies on. The same section also names the torn held-list write.
- G2: a FIFO at the run results path hangs a farm run. The section also says a link inside the run directory is followed, though the doc says a linked file sends nothing.
- G3: a results file over about 6 MiB overflows the relay buffer.
- G4: a stalled dependency fetch hangs the gate call while its lease blocks the farm. Its fix text reads: "bound the dependency step with a deadline of its own, and give the fetch a client with a timeout".

**Changes and the decision each traces to:**
- C1, `internal/farmserve/treestore.go` (G1): `leases`/`broken` replace `active`, and `joinLease`, `leaveLease`, `removeRepository` and the new `discardBroken` rule are added. In `internal/farmserve/connection.go`, `answerLease` calls `joinLease` and `endLease` replaces `removeRunDir` in `answerLease`, `endRun` and `cancelRun`.
- C2, `markHeld` writes through `fsx.AtomicWriteBytes` (G1): the G1 section names the torn list from `os.WriteFile`.
- C3, `internal/farmserve/doc.go` tree store lines: forced by C1.
- C4, `held()` moves into `treestore_integration_test.go`: forced by C1, since no production caller is left.
- C5, `TestTreeStoreIsMadeAnewAfterAFailedCheckoutOnceNoLeaseReliesOnIt`: forced by C1 (the test of G1).
- C6, `resultsFileChunks` does an `Lstat` and refuses anything but a regular file (G2). The doc comment, the `runSession.run` doc and the `farmserve/doc.go` "of another kind" line come with it.
- C7, `fifo_unix_test.go`, `fifo_other_test.go`, the new FIFO row, and the link row moved to a target inside the run directory (G2): G2's section names the inside link.
- C8, `farmwire.ResultsBufferBytes` and the `RunBufferBytes` doc (G3). The `runRelay` changes `resultsBuffered`, `receive`, `next` and `close` come with it, and so does the `farmlisten/doc.go` buffer wording.
- C9, `TestRelayBuffersForALaggingClient`: forced by C8 (the test of G3).
- C10, `defaultFarmDependencies` and `testRequest.farmDependencies` (G4). Also in this change: the `dependencyCtx` deadline, the fallback on `DeadlineExceeded`, the extra groups gathered under `dependencyCtx`, and the `runFarmAttempt` doc and `farmdoc.go` lines.
- C11, `stalledTree` and the new fallback row in `TestRunFarmAttemptJudgesOnTheCallersSide`: forced by C10 (the test of G4).

**Each decision and the changes that build it:**
- G1: C1, C2, with C3–C5 forced.
- G2: C6, C7.
- G3: C8, with C9 forced.
- G4: C10, with C11 forced. Only half of its fix is built: the fetch is given no client with a timeout (finding 1).

No change traces to no decision, so there is no unrequested scope.

**Findings:**

1. G4's client with a timeout is not built.
   - Severity and class: MEDIUM, scope.
   - Location: `internal/gatecli/farmattempt.go` (the `DependencySource` it builds) and `internal/farmlisten/dependencies.go:620-641` (`fetchFile`).
   - Summary: the fix text asks for a deadline *and* a fetch client with a timeout. The diff adds only the context deadline, and `fetchFile` still falls back to `http.DefaultClient` (`dependencies.go:625-627`).
   - The change description's "Design decisions" says `DependencySource.Client` is left as it is, because a whole-request `Client.Timeout` would cut a large download short. That is the writer's own call, not a recorded ruling: `## Rulings` and `Added after Discussion` are both empty in `_lym/discussion/decision-record.md`.
   - Evidence: the G4 "Fix:" line of `_lym/discussion/decision-record.md`; `internal/farmlisten/dependencies.go:363-364` and `:625-627`; `_lym/landing/summary.md` "Design decisions".
   - Fix: give the fetch an `http.Client` whose transport bounds the connection and header wait (`DialContext` timeout, `ResponseHeaderTimeout`). That bounds a stalled server without cutting a progressing download. If the writer's reading should stand instead, defer the gap to the run's parent for a ruling.

I made no tool calls and created no throwaway repositories.
