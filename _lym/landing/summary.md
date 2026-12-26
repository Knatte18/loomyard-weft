# Announce fixer commits, report send figures, forgive a vet crash

Three faults of `lym gate test` are fixed.

**The cold fixer is announced.**
A red `lym gate test --gate card` call of an agent may run a cold fixer that commits on the caller's branch.
Neither the help nor the batch implementer's prompt said so, and an agent took the fixer's reply for text to distrust.
Both now say that it may commit, and that its commits carry the subject `fix: <summary>`.
The prompt also tells the implementer to keep those commits,
and to commit with its card any fix left uncommitted in a file the card already touched.

**The report shows what a farm run sent.**
Each farm run's row in `tier_runs` of `lym gate report` now holds `transfer_seconds`, the time spent sending,
and `sent_dependencies`, the packages sent because the farm lacked them.
Before, both stood only in the run records.

**A crash of the vet tool judges no code.**
When `go vet` itself faults on a farm machine, the run is repeated once and the output names the machine,
as for a crash of the compiler.
Before, such a crash failed the call.

Closes #557
Closes #564
Closes #565

## Design decisions

- The fixer keeps its subject `fix: <summary>`, which is now documented, instead of following the card's subject with ` (fix)`.
  Its commit holds no card work, and one call can cover several cards.
- A vet crash is recognised by stack frames under `cmd/vendor/golang.org/x/tools/go/analysis/`,
  the copy of the analysis packages inside the Go distribution.
  Code under test can import `go/types` and `golang.org/x/tools` itself, but its frames never carry that prefix,
  so a test binary's own fault in `go/types` still fails.
- `tier_runs` lists no run that ended without a verdict, so the send figures of such a farm attempt are not reported.
- The help of `lym gate test` was at its size cap.
  It no longer repeats what the `--tier` and `--upto` flag texts say.

## Merge danger

**Door:** two-way
**Blast radius:** gate
