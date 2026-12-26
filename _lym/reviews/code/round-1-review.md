---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerengine/pending.go#copyPeerKey
    summary: "copyPeerKey takes the key lock and then the pending lock, while DiscoveryKey takes them in the opposite order, so a rename beside a second connection under the new name can hang the peer service for good"
    fix: "In `copyPeerKey`, make the pending store's update the outer step: run the whole body inside `records.UpdateJSON(dirs.PendingPath(), dirs.pendingLockPath(), ...)`, acquire the key lock of `to` and copy the files inside that callback, and return `pending` with every mark named `to` deleted in place of the closing `unmarkKey(dirs, to)` call. The order is then record, pending, key, as in `DiscoveryKey` and `markProved`. Both callers, `Record.learn` and `AdmitPeer`, hold the record's lock and not the pending lock, so nothing nests. This writes a pending store on a machine that had none, which `unmarkKey` avoids; unverified that no test asserts its absence. Add no test, since the interleaving cannot be forced from the public surface."
  - id: F2
    severity: LOW
    class: design
    origin: "lens:code-affected-set"
    location: lymnet/peerengine/learn.go:92
    summary: "LearnPeer, AdmitPeer and Join drop the mark and make sure of the key in two steps, so a key made in between is marked under a known peer's name, and a refused AdmitPeer or Join leaves a key no cap counts"
    fix: "Add to `pending.go` a function `keepPeerKey(dirs, peer)` that, in one `records.UpdateJSON` of the pending store, calls `ensurePeerKey` and returns the store without the marks named `peer`. In `LearnPeer` keep `unmarkKey` only on the branch that returns `errRecordUnchanged`, and call `keepPeerKey` in place of the `ensurePeerKey` call for a changed entry. In `AdmitPeer` delete the `ReadRecord` and `unmarkKey` calls ahead of the update, and call `keepPeerKey` in place of `ensurePeerKey` inside it. In `Join` delete the loop of `unmarkKey` calls ahead of the update, and call `keepPeerKey` in place of `ensurePeerKey` in the loop over `request.Found`. A policy or record write that fails after `keepPeerKey` still leaves an unmarked key, which only a machine being admitted can cause; leave that. Add no test."
  - id: F3
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerengine/pending.go#dropMarkedPastCap
    summary: "When the removal of an old key fails, the whole update of the marks is discarded, so the key DiscoveryKey just made has no mark and no cap ever counts it"
    fix: "Have `dropMarkedPastCap` keep the mark of a key whose removal failed, go on with the rest, and return the store together with the joined removal errors. In `DiscoveryKey` and `markProved`, assign that error to a variable declared outside the `records.UpdateJSON` callback and return the store with a nil error from the callback, so the marks are stored. After `UpdateJSON` succeeds, return the assigned error. Add no test."
  - id: F4
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-peer-join.md:44
    summary: "The rule says a key for a machine the record blocks never goes to make room, but BlockPeer leaves the mark, so such a key can still be removed until the blocked machine proves it"
    fix: "In `pattern/PATTERN-peer-join.md`, change \"A key for a machine the record holds or blocks never goes to make room.\" to \"A key for a machine the record holds never goes to make room.\" In `lymnet/peerengine/doc.go`, change \"is marked until the record takes its machine in, or a block names that machine.\" to \"is marked until the record takes its machine in, or a machine a block names proves it.\" Leave `BlockPeer` as it is, since a blocked machine gets no link whatever becomes of its key."
  - id: F5
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-peer-join.md:42
    summary: "The section credits the whole new rule to TestJoinedMachinesLinkAndNoOtherDoes, which checks only the bound on proved keys; the bound on unproved ones is held by another test"
    fix: "In \"The WSL bound\" of `pattern/PATTERN-peer-join.md`, add one sentence to the bullet that opens \"The keys made for callers this machine has not learned are bounded in number\": \"`TestLearningAPeerFollowsItsProvenKey` in `lymnet/peerengine` holds both bounds.\""
  - id: F6
    severity: LOW
    class: scope
    origin: "lens:code-scope"
    location: docs/security.md:12
    summary: "The security item says the number of key files is bounded now, but does not say that files unlearned callers left before the change have no mark, stay for good and are not counted"
    fix: "In the item \"Peers behind a Windows port proxy\" of `docs/security.md`, add the sentence \"Key files that such callers left before the bound existed carry no mark, so they stay and are not counted.\" Add the same fact as a bullet to the list under \"Review alone holds these bounds\" in `pattern/PATTERN-peer-join.md`."
  - id: F7
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: lymnet/netdirs/netdirs.go:54
    summary: "The comment on PeerPendingName says the store holds keys no connection has proved, but it now also holds proved keys of machines the record has not taken in"
    fix: "Change the first line of the comment on `PeerPendingName` to \"PeerPendingName is the store in the peers directory of the keys made for machines the peer record has not taken in.\" Keep its second line."
---

The change does what the board entry asks.
Every key file an unlearned caller can leave from now on is marked and counted, the oldest goes first, and both tests the entry needs are there.
No finding lets an unknown caller behind the port proxy get past the bound on a machine whose files can be deleted.

I ran `lym gate test ./lymnet/peerengine ./lymnet/peerservice --tier tier0 --tier tier1`: 144 tests passed, none failed and none were skipped.
The two locking findings, F1 and F2, come from reading the code; I did not reproduce either.

### [MEDIUM] A rename and a second connection under the new name can deadlock

**Location:** `lymnet/peerengine/pending.go`, `copyPeerKey`

**Issue:** `copyPeerKey` holds the key lock of the new name when `unmarkKey` takes the pending lock.
`DiscoveryKey` holds the pending lock when `ensurePeerKey` takes that same key lock.
`filelock.Acquire` waits without a limit.
A renamed peer that is dialled while it dials can therefore leave both connections waiting forever.
The record's lock is held too, so every later exchange hangs until the service restarts.

This order is older than the diff.
It is raised here because the diff makes `LearnPeer` take the pending and key locks inside the record update, and this is the one path there that takes them in the wrong order.
Only a peer the record already holds can cause it.

### [LOW] The mark and the key are settled in two steps

**Location:** `lymnet/peerengine/learn.go:92`, with `AdmitPeer` in the same file and `Join` in `lymnet/peerengine/join.go`

**Issue:** Each of the three removes the mark first and makes sure of the key later, under separate locks.
If the key file is missing at the first step and another connection makes it before the second, the key is marked although its machine is now a known peer.
Enough unknown callers could then push it out, until the peer's next admitted connection removes the mark.
The comment at `learn.go:98` rules this out, wrongly.

`AdmitPeer` and `Join` also remove the mark before they know the outcome.
A refused admission or join then leaves a key that has neither a mark nor an entry.
Only the operator's own commands reach that.

### [LOW] A failed removal leaves the new key uncounted

**Location:** `lymnet/peerengine/pending.go`, `dropMarkedPastCap`

**Issue:** `DiscoveryKey` makes the key file before the cap is applied.
If an old key cannot be deleted, the error discards the whole update, and the new key's mark with it.
The next call finds the file and gives it no mark.
While the fault lasts, each new name leaves one more uncounted file, which is the growth this task closes.

### [LOW] The rule on blocked machines is not what the code does

**Location:** `pattern/PATTERN-peer-join.md:44`, and `lymnet/peerengine/doc.go`

**Issue:** `BlockPeer` does not touch the marks.
A machine blocked by name before it was ever learned keeps a marked key, which either cap can remove until that machine proves it.
The block still holds, so only the text is wrong.

### [LOW] The pattern file names the wrong test for part of the rule

**Location:** `pattern/PATTERN-peer-join.md:42`

**Issue:** The section says `TestJoinedMachinesLinkAndNoOtherDoes` holds every rule in the list but the first.
For the new rule, that test shows that a proved key past the bound goes and that a known peer still links.
The bound on unproved keys is checked only by `TestLearningAPeerFollowsItsProvenKey`.

### [LOW] The documents leave out the key files from before the change

**Location:** `docs/security.md:12`, and "The WSL bound" in `pattern/PATTERN-peer-join.md`

**Issue:** The entry asks for the item to be rewritten to what is left.
Files that proving callers left earlier have no mark, and nothing marks them later, so they stay and are never counted.
The change description says so, but neither document does.

### [LOW] A comment on the store of marks is out of date

**Location:** `lymnet/netdirs/netdirs.go:54`

**Issue:** The comment describes the store as holding only keys that no connection has proved.
It now holds proved keys as well.

## Focus answers

- **Paths that make a key.** `DiscoveryKey` marks every key it makes for a caller.
  A handshake broken off before the proof, or a proved connection that asks for a farm or relay connection, leaves an unproved mark, which is counted.
  Every refusing verdict of `LearnPeer` keeps a mark unless an entry or a block has the name.
  The exception is F3.
- **A known peer's key.** Marks stored before the change read as unproved, and an admitted connection removes any that remain.
  The gaps are the window in F2 and the wording in F4.
- **Locks and partial failure.** See F1, F2 and F3.
- **Refused callers.** `KeyName` gives the name the proving key was made under.
  A caller whose claimed key an entry or block holds leaves the key for its stated name marked as unproved, so it is still counted.
  Repeated and alternating callers only move a mark to the end.
- **Tests.** By reading, both changed cases fail without the change: the oldest proved key would still be there.
  The integration case goes through the port proxy path, and each caller waits for its verdict, which is sent only after the oldest key is gone.
  I found no dependence on timing.
- **Claims in the documents.** What the greeting holds, the consequence for the other machine and the way back match the code.
  The exceptions are F4, F5 and F6.
- **The second commit.** The race is real: a sync under way could offer release 2 after release 3 was deployed.
  Waiting for a sync that starts after the deploy removes it.
  The assertions are unchanged, and the later wait is at least as long as before.

## Rejected

- `lens:code-scope`, MEDIUM: the commit to `internal/farmlive/ownfarmserver_integration_linux_test.go` is unrequested scope.
  The run's verify gate failed on that test, and the commit is the repair of that failure, as `_lym/kept/gatefix/Darn-Write-5-0/verify/reply-1.md` records.
  Reverting it would bring the race back.
- `lens:code-correctness`, part of its first finding: `markProved` adds a new path to the deadlock.
  Both `markProved` and `copyPeerKey` run only under the record's lock, so they never wait on each other.
  The conflict with `DiscoveryKey` is real and is F1.
- `lens:code-correctness`, LOW: a failed policy or record write after the mark is gone leaves an uncounted key.
  Only a machine being admitted can cause it, and the next admitted connection settles it.
  F2 names it as a case to leave.
