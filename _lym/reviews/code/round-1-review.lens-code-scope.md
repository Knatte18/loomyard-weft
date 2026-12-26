```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points (lens code-scope).

**Decisions** (the record has no `Added after Discussion` entry)
- G1: keep no key file for an unlearned caller, or bound their number and drop the oldest unlearned one first.
- G2: a known peer's key file is never dropped.
- G3: a test makes more unknown callers than the bound and sees that a known peer still links.
- G4: the change description says whether the greeting can be cut without breaking a join.
- G5: rewrite the `docs/security.md` item to what is left, and the rule in the pattern file with it.

**Per change**

| Change | Traces to |
| --- | --- |
| `pending.go`: `Proved`, `markProved`, a cap per kind in `dropMarkedPastCap` | G1 |
| `learn.go`: `settleRefusedKey` keeps and notes the mark for a refused caller | G1; it unmarks for a held or blocked name under G2 |
| `learn.go`: unmark and `ensurePeerKey` moved into the record update, `ensurePeerKey` dropped from `learn` | G2 (closes the gap between unmarking and admission) |
| `pending_test.go`: renamed and extended subtest | G1, G2 |
| `meeting_integration_test.go`: `callUnlearned`, 257 callers, beta restarted; `runBehindProxy` returns `stop` | G3; the signature change is forced by it |
| `docs/security.md`, `pattern/PATTERN-peer-join.md` | G5 |
| `doc.go` of `peerengine` and `peerservice` | forced by G1 |
| `internal/farmlive/ownfarmserver_integration_linux_test.go`: `awaitSync` and a new wait before `farmFor` | **none** |

**Per decision**
- G1: `pending.go`, `learn.go`. Built for keys made from now on; see finding 2 for earlier ones.
- G2: `learn.go`.
- G3: `meeting_integration_test.go`.
- G4: `_lym/landing/summary.md`, section "What the greeting tells an unknown caller". Built.
- G5: `docs/security.md`, `pattern/PATTERN-peer-join.md`. Built except for finding 2.

**Findings**

1. **MEDIUM, scope**, `internal/farmlive/ownfarmserver_integration_linux_test.go:194-198, 242-243`
   - Summary: commit `4a3fc1fde` changes a farm release test that no goal point asks for and no traced change forces.
   - Evidence: the test drives `farmserve.RunPeerService` with no `Discovery` set (lines 139-150), so none of the changed key-mark code runs through discovery there. The entry's `touches` list names only `lymnet/peerengine`, `lymnet/peerservice` and the two documents. The commit has a subject line only, with no body and no trailer, and the change description does not mention it.
   - Fix: take the commit out of this change by a revert commit, or have the parent rule it in.

2. **LOW, scope**, `docs/security.md:11-13, 135-142` and `pattern/PATTERN-peer-join.md`, "The WSL bound"
   - Summary: G5 asks for the item to say what is left, but neither document names the key files that earlier proving callers left. They have no mark, so they stay for good and no cap counts them.
   - Evidence: `lymnet/peerengine/pending.go:55-57` gives an existing key no mark, and `pending.go:90-92` leaves an unmarked key unmarked. The change description names this under "What is left", while `docs/security.md:13` says "their number is bounded now".
   - Fix: add one sentence on those files to the security item, and to the pattern file's review-only bounds.

**Tool calls:** none. No throwaway repository was created.
