```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out, by building cases where they go wrong.

1. **MEDIUM. D3, "A key counts as recorded once a connection has proved it. Until then the next answer from that node replaces it" (F1, F8).**
   - Summary: peers approved today have an unproven key right after the upgrade, so their entries can be taken over.
   - Case: Septim installs the new build and holds Neve's entry from today's approval. No connection has ever proved that key, because D15 says today's build "knows no key proof". Another process on Neve's node then dials as `neve` with a new key. By this bullet the new key replaces Neve's.
   - Evidence: it contradicts D3's new Bound, "Neither can take a known peer's entry", and the next bullet, "A new key under a known name is never taken by itself". D15 also says "the peers it approved keep their trusted orch mail", and here that binding would drop. The rule needs to count a key from today's approval as recorded.

2. **MEDIUM. D7, "records the failed release's serial as refused … Until a newer release arrives it shares none, and it puts in none but the kept copy" (F4).**
   - Summary: a failure caused by the machine blocks a good release there until someone deploys another one.
   - Case: the farm user's disk is full when release N arrives. The server fails, and the peer service swaps back to N-1 and refuses N. The operator frees the disk, but N stays refused. The operator's own `lym` there is N and the farm server is N-1, so the builds differ until a further deploy.
   - Evidence: the bullet gives no way forward ("`lym peer list` names the failed release and its cause"). The first-upgrade bullet does give one, "mend the cause on that machine, or deploy a newer release". `await` and `swap` in `lymnet/farmserve/update.go` already keep machine faults (`retryClause`) apart from refusals recorded for good.

3. **MEDIUM. D7, "An install by the new build first keeps the release it replaces" (F3).**
   - Summary: a farm on the machine that signs releases never gets a kept copy.
   - Case: a signing machine joins with `--farm-for` in farm-user mode. Its releases come from the deploy, never from an install: `Decide` in `lymnet/lymrelease/decide.go` returns `DecisionNone` when `trust.Own`. `installBinary` in `tools/deploy/main.go` renames over the old `lym`, and `writeRelease` writes into the same release directory. A failed server there has nothing to swap back to at any later release.
   - Evidence: the text names the first upgrade as the only case without a copy. None of the three machines in D2's table is known to be both signer and farm-user farm, but D1 allows it.

4. **LOW. D4, "Past the cap the oldest key made for a machine that is not linked goes … A linked peer's key never goes that way" (F8).**
   - Summary: "linked" can be read as "has an open link now", which would drop the key of a recorded peer that is offline.
   - Case: Neve is recorded on Septim and switched off, and strangers fill the cap at Septim's port. If Neve's key goes, Septim can no longer prove the key Neve recorded. By D3 Neve then never takes the new one without `lym peer forget`.
   - Evidence: D6 uses "link" for the open connection ("At most one link per peer is open"). Today's code protects by approval instead: `Approve` calls `unmarkKey`. "A recorded peer's key" would be exact.

5. **LOW. D8, "When it is the last machine `--farm-for` names, the farm half drops" (F20, with F14).**
   - Summary: following D3's own way forward can turn a farm off without saying so.
   - Case: after D15's first join, Septim farms for a named list holding Neve alone. Neve is reinstalled and gets a new key, and `lym peer list` on Septim names `lym peer forget neve`. The operator runs it. Septim's farm half drops, its server stops, and Neve is learned again but not served.
   - Evidence: neither D3's bullet nor D8 says that `forget` shows this, or that `lym peer join --farm-for neve` must follow.

6. **LOW. D15, "writes this role into the record once, at its first read" (F13).**
   - Summary: the send half is fixed by whatever the hub's switch says at that one moment.
   - Case: a paired machine has `gate.farm.enabled` false in its only hub when the upgrade lands, and the operator sets it true the next day. Today that is enough to send. Now the send half was written as off, so runs are refused until `lym peer join --send`.
   - Evidence: the bullet "It sends when it has an approved peer and a live hub with `gate.farm.enabled` true" still reads as a standing rule, and D12 says that switch "alone decides whether a hub's code may leave the machine". The text should say that this step is then needed.

No further tool calls were made, and no throwaway repository was created.
