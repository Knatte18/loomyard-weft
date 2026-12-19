---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shellguard/rows.go:403
    summary: The peer-grant steer says every lym peer verb that changes which work this machine takes or hands out is refused, but the new slots verb is such a verb and the row deliberately leaves it out, so the text agents read overstates the guard and tells the orch it may not run the verb the board entry hands it.
    fix: "In internal/shellguard/rows.go, reword steerPeerGrantDeny (line 403) so it names what the row refuses, for example: a lym peer verb that approves a peer, turns serving on or keeps a language row off is refused here; only the operator does so, from a shell outside any lym session, so ask the operator. Keep it free of quotes and backslashes (checked at init). noticePeerGrantDeny derives from it. Unverified: whether a shellguard test or golden (such as internal/shuttleengine/claudeengine/testdata/settings-golden.json) pins the steer text; update any that does in the same edit."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/peercli/slots.go:318
    summary: The old cap and the pool before and after, shown before the yes and returned as previous_slots, come from a record read outside the record lock, while SetSlots writes from its own locked read, so a concurrent change to another peer makes the shown and reported figures differ from what was written.
    fix: "Have peerengine.SetSlots (lymnet/peerengine/record.go) also return the cap it replaced, read under the lock inside its UpdateJSON callback, and have runSlots report that value as previous_slots instead of the cap from its earlier ReadRecord. Update the one other caller, the SetSlots row in lymnet/peerengine/peerengine_test.go, for the new return value."
  - id: F3
    severity: LOW
    class: scope
    origin: handler
    location: internal/peercli/cli_test.go:662
    summary: Only the positive case of slotsOnlyWayForward is tested (approved peer, accepted hubs, a new cap); none of the conditions that keep approve's no-terminal refusal from naming lym peer slots is held by a test, though each is a cheap in-memory row.
    fix: "In the slots subtest of TestPeerVerbs in internal/peercli/cli_test.go, beside the existing no-terminal approve assertion at line 662, add a small table of no-terminal approve calls whose refusal must not contain `lym peer slots`: one with --hubs naming an origin other than peerHub, one with --slots 2 (the cap already held), and one for an unapproved peer such as twin. Each row asserts a non-zero exit and that the output lacks the substring. Unverified: that each row fails once the matching condition in slotsOnlyWayForward is removed."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:47
    summary: "The blast radius names peercli, but the diff also adds peerengine.SetSlots, which rewrites the peer record and the policy file the farm server reads at every lease, so a defect there breaks farm serving, not only the peercli command."
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** peercli` to `**Blast radius:** farm`."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:206
    summary: The user-facing texts that say when approve's no-terminal refusal names lym peer slots leave out two conditions the code applies, no --offer token and a --slots that differs from the cap held.
    fix: "Add the two conditions, no --offer token and --slots left out or different from the cap held, to docs/gate-farm.md lines 206-207, to the matching paragraph that internal/peercli/doc.go adds (after line 252), and to the approve Long in internal/peercli/cli.go that reads 'for a peer approved already whose hubs stay as they are'."
---

The diff does what the board entry asks.
`lym peer slots` changes the cap of an approved peer alone, through `peerengine.SetSlots`, under the record lock and with the policy rewritten.
Before the yes it shows the old and new cap, the pool before and after and the threads.
`--yes` answers the question, and `refuseGrant` runs before anything else, so a strand or a tent is refused with or without `--yes`.
`approve`'s no-terminal refusal names the verb only in the cap-only case.
The docs, the package docs and the PATTERN background describe the verb.
No finding blocks.

### [LOW] Peer-grant steer overstates what the guard refuses

**Location:** `internal/shellguard/rows.go:403`

**Issue:** `steerPeerGrantDeny` reads "a lym peer verb that changes which work this machine takes or hands out is refused here".
`refuseGrant` (`internal/peercli/verbs.go:48-52`) and the `doc.go` "Granting verbs" section now put `slots` in that class.
The row's `Forms` (`rows.go:846`) leave it out on purpose, which `summary.md` explains and the board entry needs, since the orch runs the verb over the admin link.
The steer reaches every agent's instructions, so it now tells the orch that such a verb is refused, which contradicts the route the board entry describes.

### [LOW] The shown and reported figures come from an unlocked read

**Location:** `internal/peercli/slots.go:318`

**Issue:** `runSlots` computes `previous`, `record.Pool()` and `changed.Pool()` from a `ReadRecord` taken outside the lock (`slots.go:318-336`) and reports `previous_slots` from it (`slots.go:350`).
`SetSlots` (`lymnet/peerengine/record.go:547-555`) re-reads under the lock, and only `pool_slots` comes from the written record.

### [LOW] slotsOnlyWayForward's negative conditions are untested

**Location:** `internal/peercli/cli_test.go:662`

**Issue:** The focus asked which conditions of `slotsOnlyWayForward` (`internal/peercli/approve.go:193-236`) a test holds.
Only the positive case is asserted, at `cli_test.go:662-666`.
No row covers a peer that is not approved, a pending offer, an `--offer` token, `--hubs` naming other hubs, or `--slots` equal to the held cap.
Each of these conditions keeps the refusal from sending the operator to a verb that would not make the change they asked for, and each is a cheap in-memory row in the existing harness.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:47`

**Issue:** `SetSlots` in `lymnet/peerengine/record.go` writes the peer record and calls `writePolicy`, whose file the farm server reads at every lease (`docs/gate-farm.md` "Parallel settings on the farm").
A defect there breaks farm serving.
`peercli` names only the command.
The `two-way` door holds, since the record and policy shapes are unchanged.

### [NIT] The documented conditions for naming lym peer slots are incomplete

**Location:** `docs/gate-farm.md:206`

**Issue:** `slotsOnlyWayForward` also requires no `--offer` token (`approve.go:194`) and a `--slots` that differs from the held cap (`approve.go:213`).
The function's doc comment and `summary.md` state both conditions.
`docs/gate-farm.md`, the `peercli` package doc and the `approve` help Long leave both out.

## Rejected

- Side effects of `approve` that `SetSlots` lacks (`ensurePeerKey`, `unmarkKey`, `SyncLinkLine`): the peer's key and mode stay unchanged, so none of them applies to a cap change. The test confirms `authorized_keys` stays unchanged.
- `setupNote(..., false)` in `runSlots` against `farmUserNote`'s `true` in approve: a cap change alters no root-step input, and `keep-off` uses the same `false`. Not a defect.
- `slotsOnlyWayForward` naming `slots` with neither `--hubs` nor `--slots`: the refusal offers it as one way forward beside the terminal run, which still covers a change of hubs. Not a defect.
- Approve messages in `lymnet/farmserve`, `internal/gatecli` and `internal/gateslot` that name `--slots`: each concerns an offer, a hub change or the retired key, not a cap change alone.
