---
round: 1
focus:
  - "Coverage of the pass goroutine: trace every network git call an in-process pass can make, beyond the five paths the record names, and settle whether each goes out under networkContext(). Start at the context.Background() arguments: Board.writePushed (reached from SetBoardStatus in battenCommitStatusDeps and possibly the board claim row), WriteHold and the other hold writes, landingDeps' OwnedElsewhere, pairteardown.ReadRunPulled, and anything armAt runs before gateNetworkCalls."
  - "Moving gateNetworkCalls from wire to armAt (arm.go, inprocess.go): settle which verbs and callers now set or skip the gate compared with before, including armAt's early returns, any caller of wire that does not pass through armAt, and whether a hand pass's process gate now holds a verb or start step that must not wait."
  - "Gate admission around locks (fabricengine Bolt.PushRecorded, Bolt.Sync/coalescePush, PullThenCommitWritten, pushOwnerAttempt, the records push): settle whether any path can wait at a pause while holding a lock other processes wait on, and whether nested admissions on a carried gate pass."
  - "A cancelled or ended wait at the gate: follow the returned context error through the owner pre-flight, claimStart, the owner writes (including an unpushed local commit), the catch-up registration and the board sync, and settle what state and message each leaves."
  - "passgate_integration_test.go: settle whether each new row fails if its own path loses the context, or can pass because an earlier call on the same path stops at the gate; also whether the owner pull, prime claim, entry claim and registration are each exercised."
  - "Claims in docs/overview.md, the new doc comments and the commit messages (notably 'board pulls and writes'): check them against the code. Also check that the comment lines removed or merged in arm.go and landingdeps.go to meet the file-length ratchet lost no information."
---

Seed focus only; no round has been judged yet.
