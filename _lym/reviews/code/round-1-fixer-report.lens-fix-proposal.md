```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (F1, F2), looking for a case where each is wrong.

**LOW: F1's new sentence promises a row that some attempts never get.**

Changed text:
- `internal/gatecli/report.go` Long: "A farm attempt with no verdict that sent something has a row marked no_verdict".
- `report.go`, the `runReport` doc comment: "It also lists each farm attempt with no verdict that sent something".
- `internal/gatecli/doc.go` under `# Report`: the same sentence.
- `_lym/landing/summary.md`: "A farm attempt that ended without a verdict and sent something has its own `tier_runs` row".

Concrete case:
1. The dependencies and the tree go out, so something was sent.
2. The connection to the farm then fails, with no deadline passed and no cancel.
3. `farmcore.AttemptEndOf` (in `lymnet`) sees not finished and `Failed`, and returns `EndFallback`.
4. `internal/gatecli/farmattempt.go:724` returns `tierResult{fallback: err.Error()}` before lines 783-790 set `TransferSec` and `SentDependencies`.
5. `farmroute.go:375-376` returns without calling `writeRecord`, so no run record or `tier_runs` row exists and the sent figures appear nowhere.

The same applies when `tree.Write` fails after the dependency archives went out. The review's `## Rejected` bullet says that attempt "has no verdict, which F1 covers", and the code disproves it.

The code change itself is right for every attempt that has a record. Only the wording is too broad, and it needs to exclude an attempt that falls back to this machine.

**F2:** no finding. `--upto`'s flag text still says manual tiers are left out of a range, and the deleted line was untrue for `--gate`.

No throwaway repositories created.

Tool calls:
- `grep` for fallback, `writeRecord` and send sites in `farmroute.go` and `farmattempt.go`: my context lacked the record-writing paths.
- Read `farmroute.go:372-439`: I had not seen how a fallback result is handled.
- Read `farmattempt.go:668-691`: I had not seen where `transfer` and `dependenciesSent` are set.
- `grep` for `AttemptEndOf` under `internal`: I had not seen its definition; it found nothing.
- `grep` for `AttemptEndOf` in the `lymnet` module, plus `no_verdict` in `docs/gate-farm.md` and `contracts/specs`: the definition is outside this repository, and I had not searched those docs. The docs search found nothing.
