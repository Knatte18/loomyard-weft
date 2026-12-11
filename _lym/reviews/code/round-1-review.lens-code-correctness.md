```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the farmlisten diff. I ran each added function and branch on concrete inputs.

**Functions and branches, the case run on each, and the result**

- `runTentPeerWhenAsked` (linux), env unset: returns, so `TestMain` goes on to `HermeticGitEnv` and `tmuxkit.Main`. Correct.
- `runTentPeerWhenAsked` (linux), env set to a socket path: runs `dialAndHandOver` and exits 0, or exits 1 with the error on stderr. It never reaches `tmuxkit.Main`. Correct.
- `runTentPeerWhenAsked` (other OS stub): a no-op that compiles beside `testmain_test.go`. Correct.
- `dialAndHandOver`, socket mode 0600 and a peer whose uid 0 maps to the host uid: the dial is allowed. The socket is a filesystem path, so it is reachable from a new network namespace; it is not an abstract socket. `conn.File()` dups the descriptor and `Sendmsg(3, …)` sends it over the descriptor `ExtraFiles` installs as 3. Dial failure, `File()` failure and `Sendmsg` failure each return a wrapped error, which reaches the parent through `peer.Wait`'s error and the output buffer. Correct.
- `dialFromTent`, `Socketpair` failure: Fatal. Correct.
- `dialFromTent`, `Start` failing with EPERM/EACCES (userns or netns denied, uid_map write denied): skips, and the `peerEnd` close was already done before the check. Any other `Start` error is Fatal. Correct, and it matches the `creelengine` precedent.
- `dialFromTent`, peer exits non-zero: Fatal with the output. Correct.
- `dialFromTent`, peer hands over: the in-flight descriptor keeps the connection alive after the peer exits. `Recvmsg` into a 1-byte buffer with `CmsgSpace(4)` gets n=1 and one rights message with one fd. `FileConn` dups it and the received file is closed. Cleanup closes conn and testEnd. Correct.
- `dialFromTent`, `Recvmsg` error or n==0, a parse error, or a count other than 1: each is Fatal. Correct.
- `jsonLine`: marshals one message plus a newline. Marshal cannot fail on `SocketMessage`, so the panic is unreachable. Correct.
- Row `ALeaseRequestIsAnswered` (kind 8, protocol 13, non-nil request): passes the kind and protocol checks and is admitted. `h.lease` → `newRelay` returns "no farm is connected" at once (relay.go:116), and the refusal is sent. Decode returns a LeaseAnswer that is not granted and whose refusal holds the text. Correct.
- Row `ALeaseOfAnotherProtocolIsRefused` (protocol 1, `&LeaseRequest{}`): passes the kind check and is refused with "…protocol 1 and the farm listener protocol 13" (socket.go protocol branch). Both wanted substrings match. Correct; same assertions as the removed `TestSocket` case.
- Rows for a RunStart first, a Provision (13), an UpdateRequest (4), an unknown kind (99), and a LeaseRequest with a nil request: each hits `first.Kind != FrameLeaseRequest || first.LeaseRequest == nil`, logs and returns, and the deferred `conn.Close` runs. The reader goroutine had already read the whole one-line write, so the receive queue is empty at close. The peer therefore gets EOF, not ECONNRESET, and `Decode` returns `io.EOF` exactly. Correct.
- Row `ALineThatIsNoJSONIsClosed`: the reader's `Decode` fails on 's', the goroutine cancels, `serveClient` returns from the first select and closes conn, and the test reads `io.EOF`. Correct.
- Failure detection: a listener that answered any of the closed rows makes `Decode` return nil and the row fails. One that held the connection open hits the 1-minute deadline, gives a timeout error that is not EOF, and the row fails. Correct.
- `testmain_test.go`: the peer role is dispatched before `HermeticGitEnv` and `tmuxkit.Main`, which is what PATTERN-test-isolation asks for. Other tests are unaffected, because the env var is set only in the peer's `Env`. Correct.
- `doc.go` claims, checked against socket.go:
  - A first message that is no lease request closes the connection. Matches the first-message check.
  - So does a non-run-request message after the grant. Matches the post-grant check.
  - The listener does not check `Worktree`. Matches: `LeaseRequest.Worktree` is only shown in the queue report (runmessages.go:29), and `h.lease` forwards the request unchanged.
  - The listener relays the commands and does not render them. Matches: `relay.start(*start.RunRequest…)`.

  All correct.

**Findings**

- NIT, design, `internal/farmlisten/tentpeer_linux_test.go:172` (the `Recvmsg` in `dialFromTent`): `unix.Recvmsg` runs without `MSG_CMSG_CLOEXEC`. The received descriptor is not close-on-exec until `received.Close()`, and in that window a parallel sibling subtest's `peer.Start` can inherit it. No assertion changes: the listener's close still gives EOF to every client copy, and the sibling peer exits at once. It is still an fd leak across a fork. Passing `unix.MSG_CMSG_CLOEXEC` as the flags closes it. Evidence: tentpeer_linux_test.go lines 172 and 184–186 in the diff, and `t.Parallel()` in the subtests at diff line 267.

No other findings under this lens.

Throwaway repositories created: none.

Tool calls:
1. Read `farmwire.LeaseRequest` and `hub.lease`/`newRelay` in relay.go and state.go. My context held neither the `Worktree` field the doc claim names nor whether the no-farm path refuses at once or waits.
