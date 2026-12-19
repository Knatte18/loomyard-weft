```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: check that each way forward the fix introduced can be carried out from the state it names and makes progress.

**LOW** — the D5 process-count acceptance bullet: "the change description names the processes its table rows add, and the comparison leaves them out."
- **Summary:** the bullet doesn't say how the comparison leaves those processes out. D7's after figure is one per-package count from `package_costs`, which reports no per-test or per-row split. So the only way to do it is to subtract the named count from that figure, and the bullet should say so. Without that step, a reviewer has two numbers and no rule for joining them.
- **Evidence:** `internal/gatecli/report.go:328-333` keys `latest` by package and tier only. `internal/gatecli/ratchet.go:225-233` records one cost per package and nothing per test.

Checked and found workable:
- **D7's measuring calls:** `tier1` exists in the gate config (`covers: [0]`), and `--no-carry` exists. A run that isn't carried writes `PackageCosts` per package that measured and didn't fail (`ratchet.go:225-233`), and `report.go:328-333` surfaces that as `latest`. Reading right after each call gets that call's figures. The before call must pass for a package to get a cost, which the unchanged tree should do.
- **D3's new Review bullet:** a grep for the listed markers in D2's new files carries it out.
- **D6's "kept assertion that fails on its break":** it is something the writer names in the list, and that can be done.
- **D2's moves:** each names an existing function and stays within D3's counts.
- **The new Open risks question:** the parent can answer it with a yes or no.

No throwaway repository created.

Tool calls:
1. `grep` for the `PackageCosts` writer in `internal`: my context didn't show where run records get their costs.
2. `ratchet.go:205-240` and the gate config attempt: to see when a cost is recorded. The config call failed on its syntax.
3. `lym config --help` and the tier runs of the slug's records: to find the config verb. The slug has no tier runs yet.
4. `lym config gate --print`, grepped for tiers: to confirm a `tier1` exists and what it covers.
