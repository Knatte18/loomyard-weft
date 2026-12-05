```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1 to F7) and build a concrete case where each is wrong.

No findings.

- F1 (`movedOnAt` using `StartedAt`, else `At`): I found no breaking case. A next step that began before the hand-back would give a negative settle time, but a step cannot begin before its predecessor's stop is settled. A run of folded repeats keeps the first call's `StartedAt`, which is the right end point.
- F2 (dropping `KindSettle` and `KindTriage` from `importantKinds`): the driver's settle events (`internal/loomcli/drivewiring.go:247-251`) carry no `Class`, so the `ClassLymSettle` shortcut at `internal/hubevents/importance.go:40` does not keep `go-rule` resteps important. The only `ClassLymSettle` references outside tests are the definition, `Important` and `internal/reportengine/digest.go:272`, so no writer sets the class on a settle. Settles by `tackler`, `arbiter`, the operator and the orch still pass through `callerOf`. `internal/reportengine/digest.go:278` classifies by kind and is independent of `Important`.
- F3, F4, F5: these are wording changes, and I found nothing they contradict.
- F6 (logging instead of failing when `digest.md` does not write): the record is already written and committed before the digest write. The next append or replay renders the digest again, so a skipped digest loses nothing.
- F7 (one hand-back per stop index, latest `At`): two records at one index with different classes keep only the later one's class, which is the intended behaviour for a re-stop of one stop. Records with an index below 0 were already rejected by the range check, so merging them under one key changes nothing.

Throwaway repositories created: none.

Tool calls (one):
1. `grep` for `ClassLymSettle` plus a read of `internal/loomcli/drivewiring.go:240-255`. My context held `Important` and the review's cite but not who sets `Class` on driver settles, which decides whether the F2 change reaches `go-rule` settles.
