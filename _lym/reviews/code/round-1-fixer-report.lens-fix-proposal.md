```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (lens fix-proposal).

Findings:

1. MEDIUM — F1, `internal/farmserve/connection.go` `closeOnceKeptOffEnds`.
   - It closes the connection when `keptOffRefused` is set and the admission is anything but kept-off or unnamed. That includes `AdmitServingOff`, `AdmitPeerUnapproved` and `AdmitOriginUnaccepted`.
   - Case: a row is kept off, the Provision is refused, then `serve off` is written and the keep-off removed in the same policy write.
   - The connection closes. The caller redials, and `beginProvision` runs again and passes through to provisioning with a serving-off verdict.
   - A caller can also close and redial in a loop while the policy flips between refusals. `refuseForKey` shows the repo already guards such loops with `closeAt(now + updateRetryAfter)`, and this close has no such backoff. A flapping policy file would make the sender reconnect every `minPolicyRecheck`.
   - The fix says "no longer returns either verdict", so this is as proposed. It still carries the repeated-reconnect risk.

2. MEDIUM — F3, `lostBriefly` in `farmchoice.go`.
   - Counting a `*farmRefusal` as brief at the first reading is unbounded. A kept-off peer with a standing refusal past `RedialGrace` is not marked failed after a failed request.
   - `decideRoute` then sets `RefusedPastGrace`, so `DecideRoute` does not wait.
   - The failed request itself was refused with a farm refusal, so the loop is bounded in practice. A farm that refuses leases while its report shows a stale refusal can still keep `lostBriefly` true for a request that failed for another reason.
   - The `again.err == nil && upCounts` branch also counts as brief when `waited` is true even though the peer never lost its connection. `waited` is set whenever `awaitPeers` waited for any peer, not the failed one. With two peers, one redialing and the other failing its request, the failed peer is never marked and is requested again in a loop.
   - Concrete case: A is redialing, B is up and returns "busy". `awaitPeers` waits for A, so `waited` is true. When A returns, B reads up, so `briefly(true)` is true and B is not marked failed. B is then requested again, and so on.
   - `TestPlaceTier_AKeptOffRunTriesAPeerBackFromARedialAgain` passes only because A is granted on its second request. If A were refused, the run would loop between A and B.

3. LOW — F5.
   - `DecideRoute` now ignores `Expected` for a run with a local candidate. The `keep` parameter of `decideRoute` still lets a waited-on expected peer count as `Up`, so an auto run waiting on a redialing farm keeps that wait.
   - This is consistent with D7 and is not a bug, but the `PeerStanding.Expected` doc still says nothing of the local-candidate exemption. The struct comment is stale.

4. LOW — F6.
   - `reachedAt` matches a record with an empty `SSH` field by name, using the destination as written. The real directory name uses the host as `ssh -G` resolves it. An alias host in `gate.farm.ssh` that resolves to another hostname never matches.
   - The throttle is then silently missed for that peer. The review flagged this as unverified, and the fixer did not note the gap in code.

5. LOW — F2, `runFarm` with `after`.
   - After `markRerun`, `cause = ""` sends the second attempt down the normal branch. That branch can call `runSkippedHere`, which runs local slots for a kept-off row. The tool-skip exception covers this on purpose.
   - It also runs `e.checkBudget`, whose rerunner for kept-off now returns the unconfirmed cause. That is fine.

Tool calls: none.
