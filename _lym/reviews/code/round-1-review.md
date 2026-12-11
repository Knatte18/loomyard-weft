---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: internal/slackengine/bridgein_test.go:40
    summary: No relay test carries delivered-to through bridgein.go deliver or bridgeout.go sendOne, so dropping either one-line mapping brings back the refused forwardee reply with every test green.
    fix: "Extend existing tests, adding no new top-level test. In internal/slackengine/bridgein_test.go give bridgeText (line 40) a deliveredTo argument written as ` delivered-to=<name>` after the reply-to, thread it through receiveRun.peerSays, and in an existing TestBridge receive delivery subtest post one reply with reply-to and delivered-to set, then assert the MachineMail the fakeMailbox records in m.delivered (inbound_test.go:216) carries that DeliveredTo. In internal/slackengine/bridgeout_test.go TestBridgeSend, set ReplyTo and DeliveredTo on one pending creelengine.MachineOutbound in an existing subtest and assert the posted text's envelope line holds `reply-to=<id> delivered-to=<name>`. Unverified: that each extended test fails once the matching assignment (bridgein.go:361, bridgeout.go:503) is removed; check it by removing it locally."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: _lym/landing/summary.md#Design decisions
    summary: An asking machine whose relay predates the field now skips a forwardee's reply silently, with no channel notice, where before creel refused it with a notice; the description says only that such a relay skips it as a malformed envelope.
    fix: "In _lym/landing/summary.md, Design decisions, replace the two sentences after the first sentence of the second bullet with: A relay that predates the field passes over a forwardee's reply as a malformed envelope and posts no notice, so the asker's wait ends only by its own timeout until that machine is upgraded. Before this change such a reply was refused with a notice. No code change: an older relay cannot be changed by this diff."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md#What changes
    summary: Commit da4282452 changes docs/research/run-time-savings-study.md, which no goal point asks for, and neither the commit nor the change description says why it is here.
    fix: "Keep the link edit: the merge base's broken link fails internal/lymcwd/docslink_test.go. Add a last bullet to the What changes section of _lym/landing/summary.md: **Docs link.** docs/research/run-time-savings-study.md links the parallel-batches study at its real path, docs/research/weaver-parallel-study.md; the old path broke the docs-link test. Name no tooling in it."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelengine/machineinbound.go:120
    summary: The goal asks to fix a defect, a forwardee's reply refused so the asker's wait never ends, and no commit of the range carries a Root-Cause trailer.
    fix: "Make a new commit (never amend) carrying the trailer, e.g. `git commit --allow-empty` with the message `Name the root cause of the refused forwardee reply` and the trailer line `Root-Cause: DeliverMachine's reply guard compared the sent message's receiver with the reply's sender, and the machine-outbound reply and bridge envelope carried no delivered-to orch to compare instead`."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Tests
    summary: The Tests section says TestStore_MachineInbound gains rows, but the diff adds no row; it extends two existing rows and renames one.
    fix: "In _lym/landing/summary.md, Tests, replace `TestStore_MachineInbound gains rows for both sides:` with `TestStore_MachineInbound extends two existing rows, one per side:`, and leave the rest of the bullet as it is."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/slackengine/bridgemessage.go:78
    summary: "The doc sentence reads that nothing may follow delivered-to, while the parser and the round-trip test accept tented=1 after it."
    fix: "In ParseBridgeMessage's doc comment, replace the sentence An optional `delivered-to=` may follow a reply-to, and nothing else. with the sentence An optional `delivered-to=` may follow a reply-to and no other field."
---

### [MEDIUM] Relay paths of the new field are untested

**Location:** `internal/slackengine/bridgein_test.go:40`, `internal/slackengine/bridgeout_test.go` `TestBridgeSend`

**Issue:** The field crosses the relay through two one-line mappings, `deliver` setting `MachineMail.DeliveredTo` (`bridgein.go:361`) and `sendOne` setting `BridgeEnvelope.DeliveredTo` (`bridgeout.go:503`).
Tests cover the parser (`bridgemessage_test.go`) and creel (`machinemail_test.go`) apart, but no relay test builds an envelope with the field: `bridgeText` writes reply-to only, and no `TestBridgeSend` message sets it.
Removing either mapping restores the defect the goal fixes while every test passes.
The rubric caps this at MEDIUM.

### [LOW] Silent drop on an older asking relay is undescribed

**Location:** `_lym/landing/summary.md`, Design decisions

**Issue:** The base parser refused more than six fields and any field after reply-to but `tented=1`.
`handle` (`bridgein.go:276-279`) answers a failed parse by passing the cursor with no notice.
Before this diff the same reply reached creel, which refused it, and `deliver` posted one notice quoting the reason.
The description states the skip but not that the operator is no longer told.

### [LOW] Docs link commit is outside the goal and unrecorded

**Location:** `_lym/landing/summary.md`, What changes

**Issue:** `da4282452` changes a research study's link.
The verify gate's docs-link test refused the merge base's link (`_lym/kept/gatefix/Darn-Write-5-0/verify/report-1.md:8`), so the edit is needed and is kept.
No `## Goal` point asks for it, and neither its commit message nor the change description records why it is in the diff.
The edit acts on no study, so `PATTERN-research-preamble` asks for no preamble change.

### [LOW] No Root-Cause trailer

**Location:** `internal/creelengine/machineinbound.go:120`

**Issue:** The goal's first paragraph describes a defect, a refused reply and a wait that never ends, so the rubric's bug-fix bullet applies.
Neither commit of the range carries `Root-Cause:`.

### [LOW] Tests section overstates the test changes

**Location:** `_lym/landing/summary.md`, Tests

**Issue:** `machinemail_test.go` adds no row to `TestStore_MachineInbound`.
It renames the reply-guard row and adds assertions to it and to the take row.

### [NIT] Ambiguous ParseBridgeMessage doc sentence

**Location:** `internal/slackengine/bridgemessage.go:78`

**Issue:** "and nothing else" reads as nothing following the field, yet `tented=1` may follow it (`bridgemessage_test.go`, `ForwardeesReplyPutsDeliveredToBetweenReplyToAndTented`).

## Focus verdicts

- Trust of `DeliveredTo` in `DeliverMachine`: not a defect.
  The holder takes the machine from the parsed sender, so a reply can name only an orch of its own machine, and that machine's app is pinned.
  This matches `cmp.Or(mail.DeliveredTo, mail.Sender)` in `receive.go:174` and does not widen it; widening to the forwardee is the change the goal asks for.
- `DeliverMachine` checking `DeliveredTo` itself: not needed.
  Only the relay program may call it, the sole parser already refuses a value that is no agent name, and a non-orch name never matches a `sent.To`, which is always an orch address.
  Leaving `DeliveredTo` out of the id-clash comparison is harmless: a replay with the same sending id, body, reply-to and post time journals nothing new.
- Mixed versions: an older relay passes over a forwardee's reply silently; see F2.
  The delivered-to orch's own reply carries no field and still parses, as the commit message says.
- Several forwards and a forward back: `DeliveredTo` is set once at delivery, so the field names the first receiver after any chain, and is empty when that receiver replies itself.
  The sending side and the receiving side pass the same `from`, `to` and `deliveredTo` to `validateMachineLine`.
- Fold and take paths: `applyMachineOutbound`, `applyCarried`, `carryRecords` and `TakeMachineOutbound` all carry the field. Holds update the entry in place.
  The reworded `journal.go` comment holds for both outbound kinds.
- Tests: the renamed row says what it checks, and the width test still measures the widest envelope, now with a delivered-to name; the relay paths are not reached (F1).
- Scope of `da4282452`: see F3.
- Doc comments: they match the code; one sentence is ambiguous (F6).
