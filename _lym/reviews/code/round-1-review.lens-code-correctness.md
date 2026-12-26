```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over each function, branch and error path the diff changes.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `LearnPeer`, bad name | `Name: ""` | Correct: refused before any lock |
| `LearnPeer`, refused | unvouched "caller", empty record | Correct: `settleRefusedKey` marks it proved, the record is unchanged, the verdict is returned |
| `LearnPeer`, refused, `settleRefusedKey` fails | pending store does not decode | Correct: the error is returned with a zero `Learned`; the old unmark step failed the same way |
| `LearnPeer`, admitted and unchanged | known peer reconnects with a leftover mark | Correct: the mark goes before the early return |
| `LearnPeer`, admitted and new | key evicted between the proof and the admission | Correct locally: any eviction has finished once `unmarkKey` has the pending lock, and `ensurePeerKey` then makes a key. The peer holds the old key, which is the documented "linked anew" case |
| `LearnPeer`, admitted, then `ensurePeerKey`, `writePolicy` or the record write fails | policy path unwritable | **Finding 2** |
| `LearnPeer`, rename | "alpha" becomes "gamma" | Correct alone; **finding 1** when "gamma" also connects at the same time |
| `Record.learn`, `peerKeyFileName` in place of `ensurePeerKey` | new vouched machine | Correct: same `KeyFile`, and the key is ensured before the policy is written |
| `settleRefusedKey`, `NameHeld` | hello "known" under another key | Correct: an entry has the name, so it is unmarked |
| `settleRefusedKey`, `BlockedKey` | blocked key under a new name | Correct: `KeyName` gives the block's name, so it is unmarked |
| `settleRefusedKey`, blocked by node alone | new name and key on a blocked node | Correct: no entry or block has the name, so it is marked proved and counted |
| `settleRefusedKey`, `Full` or unheld relay | vouched 65th machine | Correct: marked proved and counted |
| `markProved` | no mark, empty store | Correct: nothing changes |
| `markProved` | 257th proof | Correct: moved to the end, and the oldest proved key goes, never the new one |
| `markProved` | same name proved twice | Correct: it moves to the end and the count is unchanged |
| `dropMarkedPastCap` | nil, exactly 256, 257 of one kind, old marks with no `Proved` | Correct: old marks count as unproved |
| `dropMarkedPastCap`, `removePeerKey` fails | one undeletable key file | **Finding 3** |
| `awaitSync` | sync under way at the call; idle at the call | Correct: the second count is of a sync that began after the call, and `shareRelease` runs before the count |
| Unit test's key count | 1 + 256 + 255 | Correct by trace: only `unused` and `filler0` leave the unproved kind |
| `callUnlearned` and the restarted machine | 257 callers, then beta returns | Correct: eviction ends before the verdict is sent. `dropLink` drops the link before it records it closed, so the new link meets no old one |

**Findings**

1. **MEDIUM, design, `lymnet/peerengine/pending.go:125` (`copyPeerKey`). A rename and a connection under the new name can deadlock.**
   - `LearnPeer` holds the record lock. `copyPeerKey` then takes the key lock of the new name (line 127) and, still holding it, takes the pending lock through `unmarkKey` (line 141).
   - `DiscoveryKey` takes the pending lock (line 44) and then the same key lock through `ensurePeerKey` (line 50, `offer.go:296`).
   - `filelock.Acquire` blocks with no timeout. A renamed machine that opens two connections at once can leave both sides waiting forever, with the record and pending locks held. Every later exchange then hangs too.
   - The order was there before this diff. The diff adds one more path in the bad order: `markProved` holds the pending lock and takes the key lock of the key it evicts (lines 88, 96 and 178).
   - Fix: have `copyPeerKey` drop the mark after it releases the key lock, or before it takes it. `LearnPeer` already unmarks the admitted name itself (`learn.go:92`). `AdmitPeer` unmarks only the old name, so it still needs the call.
   - I read this from the code and did not reproduce it.

2. **LOW, design, `lymnet/peerengine/learn.go:92`. A failed admission leaves an unmarked key that no entry holds.**
   - The mark is removed before `ensurePeerKey`, `writePolicy` and the record write (lines 99-105). If one of them fails, the name is in no entry and its key has no mark.
   - `DiscoveryKey` gives an existing key no mark and `markProved` adds none, so no cap counts the key unless a later try is admitted.
   - Only an admitted caller gets here, so an unknown caller behind the port proxy cannot use it. The old code also unmarked early.

3. **LOW, design, `lymnet/peerengine/pending.go:112`. A failed removal leaves new keys uncounted.**
   - `DiscoveryKey` makes the key file (line 50) before `dropMarkedPastCap` runs. If `removePeerKey` fails, `UpdateJSON` discards the whole update, so the new key's mark is never stored.
   - The next call for that name finds the key and gives it no mark. While one old key cannot be deleted, each new name a caller gives leaves one uncounted file, so the bound does not hold.
   - It needs a delete that fails in the machine's own credential directory. The old loop had the same gap.
   - Fix: store the new mark even when a removal fails, or make the key only after the removal succeeds.

**Tool calls (2)**
- `lymnet/peerservice/link.go:60-420`: to see whether a closed link is dropped before its meeting is recorded, which the restarted-machine step relies on. My context lacked the file.
- `lymnet/peerservice/discovery.go:230-435`: to see that a restarted machine dials at its first read without a fired timer. My context held only a grep of it.

I created no throwaway repository.
