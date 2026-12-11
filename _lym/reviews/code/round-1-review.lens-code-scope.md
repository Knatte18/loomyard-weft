```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the decision record's Goal points and to its one `Added after Discussion` entry.

**Decisions:**
- **G1.** The Goal's Idea, first sentence: a test connects from a tented session and checks that the listener accepts only a gate tier request for the caller's own worktree.
- **G2.** The Goal's Idea, second sentence: a request naming another worktree, a raw command or a config change is refused.
- **A1.** The entry "Added after Discussion (parent, 2026-12-11)" (decision-record.md:19-23) amends G1 and G2. It asks for a test from a tent-like peer showing three things: only a lease request opens a connection; unknown and config-like kinds are refused or closed; a wrong protocol is refused. It also says to build no peer or command enforcement, and to file one board note in project closed-area.

**Changes, each traced:**
- **C1.** The new `TestSocket_TentedPeer` with its tent-peer helper (tentpeer_linux_test.go:1-225), the non-Linux stub (tentpeer_other_test.go:1-8) and the `runTentPeerWhenAsked()` dispatch in TestMain (testmain_test.go:2,16). Traces to A1:
  - the peer runs in a new user and network namespace;
  - the row `ALeaseRequestIsAnswered` shows a lease request is answered;
  - the row `ALeaseOfAnotherProtocolIsRefused` covers the wrong protocol;
  - the rows `AProvisionIsClosed`, `AnUpdateRequestIsClosed`, `AnUnknownKindIsClosed`, `ALeaseRequestWithNoRequestIsClosed` and `ALineThatIsNoJSONIsClosed` cover unknown and config-like kinds;
  - the row `ARunRequestWithNoLeaseIsClosed` pins that a raw command sent as a first message is closed.

  The stub and the TestMain hook are forced by C1: PATTERN-test-isolation requires a TestMain on every platform, and PATTERN-test-speed requires a child-process body to be dispatched from TestMain.
- **C2.** The `ALeaseOfAnotherProtocolIsRefused` subtest is removed from `TestSocket`, with its now-unused imports (socket_test.go diff lines 20-64). This is forced by C1, which carries the same case and the same assertions (tentpeer_linux_test.go:222-228). Without the removal there would be a duplicate test.
- **C3.** The doc.go gate-call paragraph gains four lines (doc.go:147-150). They state two things C1 pins: a first message that is no lease request is closed, and so is a non-run message after a grant. They also state that the listener checks neither a request's worktree nor renders a run's commands. Traces to A1, which keeps enforcement out, and is forced by C1 as the doc of the behaviour it pins.

**Decisions, each built by:**
- **G1:** amended by A1 into pinning today's behaviour. Built by C1 as A1 amends it. The own-worktree check is excluded by A1.
- **G2:** amended by A1. Built by C1: config-like kinds and a raw run request are closed, and a wrong protocol is refused. Refusing a request that names another worktree is excluded by A1 and deferred to the board note.
- **A1:**
  - test part: C1, with C2 and C3;
  - no-enforcement part: met, since the diff adds no SO_PEERCRED and no command rendering, and socket.go is unchanged;
  - board-note part: writes to the board go through `lym board` into the records store, so no committed diff can show the note. The summary says it was filed ("The peer-worktree check and listener-rendered commands are filed as a follow-up", summary.md Design decisions). This lens cannot raise a diff finding on it.

**Findings:** none. Every change traces to A1 or is forced by a change that does. No decision is left without a change, apart from the board note, which never appears in a diff. The diff adds nothing A1 excludes.

Tool calls: none. I made no throwaway repositories.
