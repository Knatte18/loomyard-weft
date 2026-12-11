```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal points of the decision record.

**Decisions.** The record is the only answer key. It has no `Added after Discussion` entries, so the Goal points are the whole list:
- G1: key the TMPDIR directory per session, once a revival can reach a session key, such as the strand GUID a run start records.
- G2: remove the directory when its session ends or when its worktree is torn down.

**Changes and what they trace to.**
- C1: `lymtemp.SessionDir` now takes an absolute owner path instead of a key, and writes a `<dir>.owner` file beside the directory (`internal/lymtemp/session.go`). Traces to G1 and G2: it names the per-session key and records what bounds the directory's life.
- C2: `Root.Sweep` now also removes a session directory and its owner file once the owner path is gone (`internal/lymtemp/sweep.go`, `sessionOwnerGone`, `removeSessionDirectory`). Traces to G2. A run directory lives under the worktree's `.lym/shuttle`, so both a session's end (the orphan sweep takes the run directory) and a worktree teardown free the TMPDIR.
- C3: a launch, relaunch or open keys on the run's record directory (`checkTenterStart` passes `recordDir`, in `internal/shuttleengine/tenter.go`). Traces to G1.
- C4: a revival finds the same record directory by the strand GUID, falling back to the worktree root (`strandSessionOwner` and `reviveRecordingTented`). Traces to G1, which is the revival-reachability condition the Goal names. The record directory, not the GUID, is the key; the Goal's "such as" allows that.
- C5: code runs key on the starting process's run directory (`CodeRunConfinement`). Traces to G1: code runs were among the starts sharing the per-worktree directory that the Goal's Seen describes.
- C6: the operator's `lym claude` session keys on the process's run directory (`internal/claudecli/machine.go`, `operatorLaunchInTenter`). Traces to G1, for the same reason as C5.
- C7: the new `sessionOwner` parameter is threaded through `tenting.ForAgent`, `forAgent`, `ForAgentUnder`, `AgentConfinement`, `tentConfinement`, `codeRunConfinement` and `reviveLine`. Forced by C1, C3, C4, C5 and C6.
- C8: `internal/lymtemp/doc.go`, `internal/shuttleengine/doc.go`, `internal/tenting/tenting.go`'s doc, `docs/overview.md` and `pattern/PATTERN-lym-files.md`. Forced by C1 and C2, which made these descriptions stale.
- C9: test updates in `root_unix_test.go` (`TestSessionDir` rewritten), the new `TestStrandSessionOwner`, and call-site updates in `tenter_test.go`, `tenterreach_test.go`, `tentcredentials_test.go` and `tenting_test.go`. Forced by C1, C2 and C4 and by the signature changes.

**Decisions and the changes that build them.**
- G1 is built by C1, C3, C4, C5, C6 and C7.
- G2 is built by C1 and C2. An opened session's directory is never removed today, so its TMPDIR lasts until worktree teardown rather than session end. That still meets G2's "or". The diff does not wire removal into each end path; it relies on the sweep running at every new run directory and in `lym cleanup`.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and both Goal points are built.

I made no tool calls and created no throwaway repositories.
