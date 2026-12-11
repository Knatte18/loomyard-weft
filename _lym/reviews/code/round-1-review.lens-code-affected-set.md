```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the affected set and whether it is covered**

1. **`doc.go` gate-call paragraph** (no-lease first message closes; a message after the grant that is no run request closes; tented session reaches the socket; no worktree check; no listener-rendered commands).
   - `socket.go` `serveClient` (the `first.Kind != FrameLeaseRequest || first.LeaseRequest == nil` return, and the `start.Kind != FrameRunStart` return after the grant): consistent. Both paths `return` with no send, and `defer conn.Close()` closes the connection.
   - `listenSocket` sets the socket mode to 0600 ("only its owner may connect"). That fits "like any other process of the user": covered.
   - `docs/gate-farm.md`, `docs/overview.md:325`, `PATTERN-gate-farm` and `PATTERN-tent-exits`: none describes what the socket answers a tented peer, so none is left stale. Covered.
2. **`socket_test.go` drops `ALeaseOfAnotherProtocolIsRefused`.**
   - The only other reference is the new row in `tentpeer_linux_test.go:149`. No testtiming keep marker, doc or fixture names the old subtest. Covered.
   - The assertions are unchanged: not nil, not granted, and the refusal names both "protocol 1" and "protocol "+ProtocolVersion. The row moved from a tier0 test to a tier1 test, so see finding F1.
3. **New `tentpeer_linux_test.go`, `TestSocket_TentedPeer`.**
   - `tiergate.Require(t, 1)`, one tier in the file: fits the tier-lint rule (`PATTERN-test-speed.md:23-29`).
   - The skip names a missing host prerequisite: fits `PATTERN-test-speed.md`'s "No test skips by design".
   - It uses `os.Args[0]`, so testtiming excludes it from prune judgment (`PATTERN-test-speed.md:378`). No rule is broken.
4. **New `tentpeer_other_test.go`, the `!linux` stub.**
   - It is a support file with no test function and names no tier. It matches the precedent in `creelengine/peerhelper_other_test.go`. Covered.
5. **`testmain_test.go` calls `runTentPeerWhenAsked()` before `gitkit.HermeticGitEnv()` and `tmuxkit.Main`.**
   - `PATTERN-test-isolation.md:33` says a `TestMain` that serves helper roles dispatches them before it calls the entry point; this one does.
   - `PATTERN-test-speed.md:267` says a child-process body runs from `TestMain` when its environment variable is set; this one does.
   - The dispatch compiles on every platform through the stub. Covered.
6. **Commit message `e314ef14`.**
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed: no departure is claimed and no assertion was widened.
   - The task's `Added after Discussion` entry asks for a board note. The commit message does not mention it; the summary says "filed as a follow-up". That is evidence for the scope lens to weigh, not a member of this lens's set.
7. **Declared PATTERN changes.** My directive declares none, so there is nothing to land.

**Findings**

- **F1.** Severity: MEDIUM. Class: consistency.
  - Location: `internal/farmlisten/tentpeer_linux_test.go:148-154`, the row `ALeaseOfAnotherProtocolIsRefused`.
  - Summary: the protocol-refusal case moved from tier0 `TestSocket` to a tier1 test that skips on hosts refusing unprivileged user namespaces. A check that needs no namespace now runs only in tier1 gates and can be skipped. That goes against `PATTERN-test-speed`'s "one `tiergate.Require` tier, lowest that fits".
  - Fix: keep the protocol row in tier0 `TestSocket`, or keep a tier0 copy, and give the tent test only the rows whose point is the namespaced peer.
  - Evidence: `socket_test.go` diff, lines 38-64 of the piece (old tier0 row); `tentpeer_linux_test.go:204` (`tiergate.Require(t, 1)`) and `:161-162` (skip); `PATTERN.md` entry `PATTERN-test-speed`; `PATTERN-test-speed.md:12-13`.

No other member of the affected set is left wrong.

No throwaway repositories were created.

Tool calls:
1. Grepped the repository for the moved subtest's name and for docs and patterns describing what the listener socket accepts from a tented peer. My context lacked the doc set outside `internal/farmlisten`.
2. Grepped `docs/gate-farm.md` for socket or tent wording and `PATTERN-tent-exits.md` for farm mentions. My context held only partial greps of these.
