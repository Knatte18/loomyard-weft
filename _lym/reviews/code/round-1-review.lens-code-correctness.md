```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each changed function and branch with concrete inputs.

**Per function and branch: the case I ran, and the verdict**

- `runSlots` / `refuseGrant`, run with `inTent` true and with strand `weaver-1`, plus `--yes`: refused before anything is parsed or read. Correct.
- `runSlots` count parse, run with `"0"`, `"-1"`, `"abc"` and `""`: `strconv.Atoi` fails or gives < 1, and the verb refuses with a way forward. Correct.
- `runSlots` with no terminal and no `--yes`: refused before the record is read, and nothing is written. Correct.
- `runSlots` with `--yes` and no terminal: no question is asked, and `SetSlots` runs. Correct.
- `runSlots` with `--yes` at a terminal: no question is asked. This matches "--yes answers that question". Correct.
- `runSlots` when `d.dirs()` or `ReadRecord` fails: the error is reported with `lym peer slots:`. Correct.
- `runSlots` with an unknown peer `twin`: refused with `approve` as the way forward, and the record is unchanged. Correct.
- `runSlots` with the same cap as the one held (2 → 2): it asks, then rewrites the record and policy with the same value. No harm. Correct.
- `runSlots` when the confirm returns an error, or a no: refused, nothing written. The way forward echoes the raw count, which has already parsed. Correct.
- `runSlots` text shown before the yes vs what is written: the old cap and both pools are computed from a `ReadRecord` taken outside the record lock. `SetSlots` re-reads under the lock and sets only this peer's cap. A concurrent approve or revoke of another peer between the read and the yes makes the shown "after" pool, and the `previous_slots` in the result, differ from what is written. `pool_slots` in the result comes from the written record. Minor; see F1.
- `runSlots` notes on a farm-user machine with no policy directory: `PolicyAwaitsSetup` gives `policyNote`. `setupNote(..., false)` matches keep-off; a cap change alters no root-step input (ports, packages). Correct.
- `runSlots` on an own-user machine (`farmUser` false): `writePolicy` returns `PolicyInRecord` or `PolicyNone`, so no note. The server reads the record. Correct.
- `peerengine.SetSlots` with an unknown peer under the lock (it was revoked after `runSlots` checked): an error is returned and nothing is written. Correct.
- `SetSlots` with slots 0: `max(slots,1)` records 1. Correct.
- `SetSlots` when the index is taken on `current.Peers` and applied to a clone of `current.Peers`: consistent, and `dropFreedParks` touches only `Revoked`. Correct.
- `SetSlots` when `writePolicy` fails: `UpdateJSON` returns the error and the record stays unchanged. This is the same ordering `Approve` and `Revoke` use. Correct.
- `slotsOnlyWayForward` with `--offer` given: "". Correct.
- `slotsOnlyWayForward` when `dirs` or `ReadRecord` fails: "", and the refusal stands without it. Correct.
- `slotsOnlyWayForward` with the peer not in the record: "". Correct.
- `slotsOnlyWayForward` when `PendingOffers` errors, or one offer is pending: "". Correct.
- `slotsOnlyWayForward` with `--slots 2` equal to the cap held and no `--hubs`: "". The approval would change nothing, so nothing is named. Correct.
- `slotsOnlyWayForward` with `--hubs` naming the accepted hub with whitespace or credentials: `TrimSpace` and `StripOriginCredentials` mirror `admittedHubs` and `cleanOrigins`, then sort and compact. Equal, so the verb is named. Correct.
- `slotsOnlyWayForward` with `--hubs ""` or a strict subset: not equal, so "". Correct.
- `slotsOnlyWayForward` with duplicate origins in `--hubs`: `Compact` after `Sort` handles them. Correct.
- `slotsOnlyWayForward` with no `--hubs` and no `--slots`: names `lym peer slots X <count>`. Correct.
- `slotsOnlyWayForward` with `--slots 0`: never reached, because `runApprove` refuses earlier. Correct.
- `runApprove` no-terminal refusal concatenation: `wayForward` + `"; peer ... approved already ..."`. The text is well formed. Correct.
- `poolNote` with pool == threads: "". With pool > threads: the note. `approvedResult` behaves as before apart from the changed way-forward text. Correct.
- `Approve` side effects absent from `SetSlots`: `ensurePeerKey`, `unmarkKey` and `SyncLinkLine`. For an already-approved peer, the key exists and is already unmarked (`pending.go:52`: a mark is a key no approval has used). The link line depends on mode and key, which a cap change does not touch. Not a gap.
- `TestPeerVerbs` slots subtest walk-through: approve with `--slots 2` from the pending offer, then the four refusals with the record compared, then yes 2 → 6 with the question text checked, then `--yes` without a terminal → 3. The assertions match the code paths. Correct.
- `TestPolicyFileFollowsEveryChange` `SetSlots` on beta: `PolicyWritten`, cap 3, port 42102 kept. Correct.

**Findings**

F1:
- **Severity:** LOW
- **Class:** design
- **Location:** `internal/peercli/slots.go:318-336`, `slots.go:345-350`
- **Summary:** The pool "before → after" and `previous_slots` come from a record read outside the lock. `SetSlots` writes from a fresh locked read, so a concurrent change to another peer makes the shown or returned figures differ from what is written. Only `pool_slots` in the result reflects the write.
- **Evidence:** `slots.go:318` `peerengine.ReadRecord`, `slots.go:336` `record.Pool(), changed.Pool()`, `slots.go:350` `"previous_slots": previous`; `record.go:547-555`, where `SetSlots` re-reads `current` under `UpdateJSON`.
- **Fix:** have `SetSlots` return the previous cap from the locked read and report that. Optionally, refuse when the locked previous cap differs from the cap shown.

No other correctness findings.

Tool calls:
1. `grep` of `Policy.Pool` and `unmarkKey` in `lymnet/peerengine`: to check what the pool counts and what approve's `unmarkKey` side effect does, since neither body was in context.
2. `grep` of `MarkedKey` in `pending.go`: to settle whether an approved peer can still hold a marked key that `slots` would leave behind.

No throwaway repositories created.
