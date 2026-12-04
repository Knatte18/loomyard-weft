```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed changes for F1 and F2, which the fixer carried out as proposed (fix-proposal lens).

no findings

Cases I tried against the proposals, from the code already in context:
- **F1, clause dropped:** the label stays true on both routes into the restore case, a single run and a rerun after a shortage, crash, slice-pressure stop, no-verdict farm attempt or tool skip. The `shortage`, `crash` and `pressureStop` cases still rank ahead of it.
- **F2, farm run whose verdict stands:** `record.Host` carries the farm machine (`farmattempt.go:477`, the one writer the parent's grep showed), so `--host local` is offered. It is a valid flag beside `--gate` and overrides a `--host farm`.
- **F2, local rerun after a farm attempt:** the rerun's own record has no `Host`, so the flag is omitted for the run that produced the restore error. The remaining advice, restore here and re-run, still applies.
- **F2, carried, fallback and refusal paths:** none reaches the restore label with a wrong `restoreOnFarm`. A carried run exits 0, a fallback never calls `report`, and a refusal returns before `runEnd` is filled.

Tool calls: none.
