```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. A proved key of an unlearned caller keeps its mark, with a separate cap of 256 for each kind.
   - Callers of `LearnPeer`: `exchange.go:249` and `farmkit/peers.go:33`. Covered: the signature and verdicts are unchanged.
   - Callers of `DiscoveryKey`: `exchange.go:374` and `relay.go:146`. Covered: a missing key is still made and marked.
   - Paths that prove a key without `LearnPeer`: `answerFarm`, `answerRelay` and `agreeOverSSH`. Covered: the key stays marked as unproved, so a cap counts it.
   - Other places that unmark a key: `copyPeerKey` is covered; `Join` and `AdmitPeer` are not (finding 3).
   - Writers of `Record.Blocked`: `BlockPeer` is not covered (finding 2).
   - Docs: `peerengine/doc.go`, `peerservice/doc.go` and `security.md` are updated. `gate-farm.md:338` says nothing of key files and still holds. The `PATTERN.md:56` index line still holds.
   - The store's name constant in `netdirs`: not covered (finding 1).
2. `MarkedKey.Proved` and the order of the marks in `pending.json`.
   - Only `pending.go` reads and writes them. Covered: the new field is optional, and an old mark reads as unproved.
3. `LearnPeer` makes the key after `learn` returns, and the entry's `KeyFile` comes from `peerKeyFileName`.
   - Covered: the name is the same one `ensurePeerKey` returned.
4. The pattern file's new rule under the WSL bound.
   - The tests the section names: not covered (finding 4).
5. `runBehindProxy` returns a third value.
   - Covered: all three calls are in the diff.
6. `awaitSync` in the farmlive test.
   - Covered: both uses are in that file.
7. Declared PATTERN changes, stencils and trailers.
   - None are declared, no stencil is touched, and there is no departure trailer to judge.

**Findings**

1. **LOW, consistency**, `lymnet/netdirs/netdirs.go:54`
   - Summary: the comment on `PeerPendingName` is stale.
   - It calls the file the store "of the keys made for machines that no connection has proved". The store now also holds up to 256 keys that a connection did prove.
   - Evidence: `lymnet/netdirs/netdirs.go:54-56`; `lymnet/peerengine/pending.go:20-28` and `:87-98`.

2. **LOW, consistency**, `lymnet/peerengine/block.go:71` (`BlockPeer`), against `pattern/PATTERN-peer-join.md:44` and `lymnet/peerengine/doc.go:100`
   - Summary: blocking a machine does not remove the mark on its key, though the new texts say a blocked machine's key never goes to make room.
   - If the operator blocks a name that has only a marked key and no entry, the mark stays until that machine next proves a key through `LearnPeer`. Until then either cap can remove the key.
   - The block itself still holds, so the effect is a false rule, not a wrong admission. Either `BlockPeer` unmarks the key, or the texts say when the mark goes.
   - Evidence: `block.go:71-94` has no `unmarkKey` call; the only one for a block is in `learn.go:122-127`.

3. **LOW, consistency**, `lymnet/peerengine/learn.go:319` (`AdmitPeer`) and `lymnet/peerengine/join.go:225` (`Join`), against `lymnet/peerengine/doc.go:100`
   - Summary: both still unmark the key before the record update, whatever its outcome.
   - An admission refused because the record is full, or a join that `Joining` refuses, leaves a key that has no mark, no entry and no block, so no cap counts it. This is the pattern the diff removed from `LearnPeer`, and it contradicts "marked until the record takes its machine in".
   - Only the operator's own join or SSH admission reaches it, so an unknown caller cannot use it.
   - Evidence: `learn.go:319-331`; `join.go:224-233`.

4. **LOW, consistency**, `pattern/PATTERN-peer-join.md:42`
   - Summary: the new rule falls under "the others by `TestJoinedMachinesLinkAndNoOtherDoes`", which holds only part of it.
   - That test checks that the first of 257 proved callers lost its key and that the known peer links again. The separate cap for unproved keys is checked in `TestLearningAPeerFollowsItsProvenKey`, which the section does not name for it. I saw no test in the diff that checks the part about a blocked machine's key.
   - Evidence: `pattern/PATTERN-peer-join.md:33-34` and `:42-44`; `meeting_integration_test.go:839-849`; `pending_test.go:265-312`.

**Tool calls**

1. Searched docs, code and config for texts about marks, key files, caps and the port proxy, and `PATTERN.md` for the index entry. My context held only the files the diff touches.
2. Searched for callers of `BlockPeer` and `ForgetPeer` and for readers of the key file names. The manifest lacked both.
3. Read the hits of the first search that was cut off, `internal/peercli/block.go` and the constants in `netdirs.go`. My context had none of them.
4. Read `docs/gate-farm.md:325-352` and searched for texts that name `lym peer forget`. The first search had shown one line of the former.

I created no throwaway repository.
