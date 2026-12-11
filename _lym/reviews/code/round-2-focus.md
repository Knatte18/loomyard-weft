---
round: 2
focus:
  - "internal/shuttleengine/tenterreach_test.go: TestTentReach must not skip by design. Check that the file carries a `!windows` build constraint, that no `t.Skip` on a GOOS check remains in its body, and that it matches how internal/tenting/sockets_test.go constrains itself."
  - "internal/tenting/sockets.go SocketProbeReport and internal/reedcli/socketprobe.go: the bind loop of the socket probe. Settle which net.Listen errors count as no reach and which are returned, whether a bind that fails on an over-long socket path can still pass a tent holding a socket grant, and whether the verb's non-zero exit reaches CheckSockets as an error matching ErrRefused. Check that the tests cover the changed path."
  - "internal/shuttleengine/tenter.go checkStart and internal/tenting/tenting.go checkOf: the message and way forward for a failing socket probe verb. Settle whether it still points the operator at approving a config that was already approved, and whether the text of the non-refusal exit still fits a start that runs the lym probe verb."
  - "internal/reedengine/strand.go removeStrandLocked and its callers (the dead-name reclaim in AddStrandUnless, the removal verb, ReplaceStrand in replace.go): the order of identity record deletion against the SaveState that persists the removal. Settle whether a failed save or failed add can leave a saved strand with no record."
  - "internal/shuttleengine/doc.go check-start paragraph and restart paragraph, and _lym/landing/summary.md `## Merge danger`: settle whether they describe the guarded directories, the socket check, the revival and code-run refusals, and the blast radius that the diff actually makes."
---

Round 2 re-reviews the areas where round 1 found problems, and the fixes made there. The reviewer still reads the whole committed diff.
