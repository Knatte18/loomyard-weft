# Card 2 — boardengine-sync-rules

**Create:**
- `plan:internal/boardengine#syncStepProgressed` -> `func syncStepProgressed(committed bool, losses int) bool`
- `plan:internal/boardengine#owedEntryStands` -> `func owedEntryStands(cur pushledger.Entry, found bool, owed pushledger.Entry) bool`
- `plan:internal/boardengine#TestSyncRules` -> `func TestSyncRules(t *testing.T)`

**Edit:**
- `internal/boardengine#syncBoard`
- `internal/boardengine#settleOwedPush`

**Uses:**
- `internal/boardengine/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** Move sync's two decisions in `internal/boardengine/sync.go` into pure functions, per D1 and D3.
`syncStepProgressed` is the step's progress rule, `committed || losses > 0`, which `syncBoard`'s step returns with `len(losses)` from `bolt.Push`;
the comment on why the appended lines count as progress moves onto the function.
`owedEntryStands` is `settleOwedPush`'s entry-equality check: true when the ledger holds an entry (`found`) whose `FirstOwed` or `LastAttempt` differs from the owed entry read before the level check.
The `pushledger.Update` callback keeps the entry when it stands and drops it otherwise, so the reads and their order are unchanged (D2).
The loop until the tree is clean stays in `fabricengine`'s `Bolt.Sync`.

`TestSyncRules` is a tier0 table test in the new internal test file `internal/boardengine/syncrules_test.go`, with two sub-tables and literal values.
Progress rows: committed with no loss, a loss with no commit, both, neither.
Ledger rows: no entry found, an entry equal to the owed one, one with a later `FirstOwed`, one with a later `LastAttempt`.
It adds about 0.1 seconds to one tier0 run.
No test reaches the equality branch today; this table is its first test.

**ImpactSummary:** Two unexported functions of `sync.go` call the new rules; `Sync`, `PusherSync` and `SettleOwedPush` keep their signatures and behaviour.
