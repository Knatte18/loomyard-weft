```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1–F6) and report only cases that break something.

**F2 — LOW** — `internal/peerengine/record.go`, `Approve`, `Revoke` and `SetServing`, where `writeSetupScript` now runs before `writePolicy`.
- The swap moves the partial failure; it doesn't remove it. If `writePolicy` fails after the script was written, the update is rejected and the record keeps its old `Setup` revision and its peer.
- The script on disk then already carries revision N+1. For a `Revoke`, it no longer holds the peer's key line.
- The operator can run that script, and the peer loses access while the record still approves it.
- A policy write failure is rarer than a render failure, so the swap is a net gain.
- The review's alternative (render both texts first, then write both files) would have closed the gap; I haven't read the code to confirm it was available.
- Evidence: `record.go` after the change, `Revoke`'s `writeSetupScript` then `writePolicy` inside `state.UpdateJSON`.

**F3 — LOW** — `internal/farmlisten/forward.go`, `setForward`, `if port > 0 { state.Port = port }`.
- After a failed ask, `Up` is false but the old port stays, so `forwardCandidates` (`Port > 0`) still hands a connecting farm `127.0.0.1:<old port>`.
- If the farm machine re-pinned that port to another hub in the meantime, the farm dials the wrong hub's forward.
- Its token handshake then fails with `ErrProof`, so the farm is safe, but it logs a proof warning.
- A port with no session behind it is no worse than the old nil case, which the SSH transport also barred.
- Evidence: `forwardCandidates` doesn't check `Forward.Up`.

**F6 — LOW** — `internal/farmserve/dial.go`, `dialGuarded`.
- The test `TheDefaultDialNeverConnectsToAnUnpinnedLoopbackPort` depends on `localhost.` resolving to loopback. On a machine whose resolver or hosts file doesn't resolve it, the dial fails and the test passes without checking the hook.
- The red-check shows the test fails with the hook broken, but only on this machine.
- `Control` runs once per resolved address and calls `d.barsLoopback`, which calls `pinnedPort`. That re-reads the policy file and warns on each unreadable read, so a loopback-resolving name with an unreadable policy repeats the `logger.Warn` for every address and every pass.
- Evidence: `pinnedPort` logs at `Warn` with no once-per-episode guard.

No findings for F1, F4 or F5.
- F1: the table rows hold the removed cases. The "no stanza" row passes even with the status check removed, but that is not a missing test.
- F4: the messages are well-formed.
- F5: `holders` counts over the same `hubs` list `hubToLink` uses, so the two agree.

Further tool calls: none. The context already held every changed file. Throwaway repositories created: none.
