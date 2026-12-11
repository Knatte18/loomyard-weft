---
verdict: APPROVED
findings:
  - id: F1
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/tentpeer_linux_test.go:98
    summary: dialFromTent receives the tent peer's connection descriptor without MSG_CMSG_CLOEXEC, so a parallel sibling subtest's peer.Start can inherit it before received.Close runs
    fix: "In dialFromTent in internal/farmlisten/tentpeer_linux_test.go, pass unix.MSG_CMSG_CLOEXEC instead of 0 as the last argument of the unix.Recvmsg call (n, oobn, _, _, err := unix.Recvmsg(int(testEnd.Fd()), make([]byte, 1), oob, unix.MSG_CMSG_CLOEXEC)). The constant is defined in golang.org/x/sys/unix for Linux, which is the only platform this file compiles on."
---

### [NIT] The received connection descriptor is not close-on-exec

**Location:** `internal/farmlisten/tentpeer_linux_test.go:98`

**Issue:** `unix.Recvmsg` runs with flags `0`, so the descriptor it installs lacks `FD_CLOEXEC` until `received.Close()` runs after `net.FileConn` duplicates it.
The subtests run in parallel, and each one starts a tent peer with `exec.Command`.
A sibling's fork in that window inherits the descriptor.
No assertion changes, since the listener's close still gives every client copy EOF and the sibling peer exits at once,
but the test leaks a descriptor across a fork it does not mean to.

## Holistic review

I judged the diff against the decision record's `Added after Discussion` entry (Option A), which amends the board entry's Goal.

- **Option A's test.** `TestSocket_TentedPeer` dials from the test binary run again under `CLONE_NEWUSER | CLONE_NEWNET`, the same clone `creelengine`'s `peer_netns_linux_test.go` uses for a tented start.
  Only a lease request of this build's protocol is answered.
  A wrong protocol is refused, naming both versions.
  A run request carrying its own command line, a provision, an update request, a lease request with no request, an unknown kind and a line that is no JSON each close with no answer.
  Each closed row asserts `io.EOF` exactly.
  A listener that answered such a request would make `Decode` return a message, and one that held the connection open would hit the one-minute deadline, so every row fails if the listener accepted what it sent.
  I ran `lym gate test --tier 1 ./internal/farmlisten -- -run TestSocket_TentedPeer -v` on this host: 8 subtests passed and none skipped (log `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261211T190812Z-tier1-1697870.log`).
- **Moved protocol case.** The `ALeaseOfAnotherProtocolIsRefused` row in the new test holds the same assertions as the subtest `TestSocket` dropped: not nil, not granted, and the refusal names both `protocol 1` and `protocol <ProtocolVersion>`.
- **No enforcement built.** `socket.go` is unchanged: the diff adds no `SO_PEERCRED` check and no command rendering.
  `doc.go` states that the listener checks neither the worktree a lease request names nor renders a run's commands, which matches `serveClient` and `LeaseRequest.Worktree`, a field only the queue report shows.
  No test claims that either check is enforced.
- **Board note.** The record asks for one board note in project closed-area.
  `lym board find SO_PEERCRED` shows note E3, `farm-socket-peer-checks`, in project `closed-area`, titled "Check the farm socket peer's worktree and render its tier commands in the listener".
  The change description says the checks are "filed as a follow-up", and the commit message leaves the note out; neither contradicts the record.
- **Test placement.** The child-process body is dispatched from `TestMain` before `gitkit.HermeticGitEnv` and `tmuxkit.Main`, as `PATTERN-test-isolation` and `PATTERN-test-speed` ask.
  The `!linux` stub keeps `TestMain` compiling off Linux, matching `creelengine/peerhelper_other_test.go`.
  The file names one tier, tier1, which a test that spawns a subprocess needs.
  The skip names a host prerequisite, an unprivileged network namespace.
- **Merge danger.** The diff changes tests and a package doc only, so `two-way` and `farmlisten` hold.

## Rejected

- code-affected-set F1 (MEDIUM, the protocol-refusal row moved from tier0 `TestSocket` to the tier1 test, which can skip): rejected.
  The rubric counts an assertion moved into another test, on the same behaviour and no looser, as not removed, and the assertions are identical.
  The record asks for the wrong protocol to be pinned from the tent-like peer, so the row belongs in the tier1 test.
  A tier0 copy beside it would be a test that duplicates covered behaviour, which the rubric's test economy flags.
