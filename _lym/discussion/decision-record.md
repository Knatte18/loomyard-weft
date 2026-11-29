## Goal

```markdown
## Why

The first Septim measurement, `docs/research/gate/septim-gate-measure.md`, left two gaps (operator, 2026-11-29):

- Its warm runs re-ran the same tree with the same cache, so `go test` answered from its test-result cache instead of running the tests.
- It ran at `-p=4` and `GOMAXPROCS=4`, Neve's gate limits, so it used about 6 of Septim's 16 hardware threads.
  Its tier1 cold of 136 s also mixes `go vet`, test compilation and test execution, so it does not say where the time goes.

## Bounds (operator, 2026-11-29)

- Nothing runs on Neve: every run executes on Septim (`ssh -p 2222 henri@192.168.1.74`, WSL2 in NAT mode).
  Neve figures come only from its gate history.
- No manual step by the operator: lym runs the script as the temporary manual gate tier `tier4`,
  whose command the orch sets in the hub gate.yaml to `bash /home/knatte/Code/loomyard-LYMHUB/septim-gate-bench/.scratch/septim-runs.sh`.
  Write the script at exactly that path, and run it with `lym gate test --tier 4 --all`.
  Tell the orch when the tier is done so it removes the tier.
- Base the script on `septim-runs.sh` of the earlier measurement (in git history of that task's report and description): the same package lists, skip list, tree transfer by `git archive` into `/dev/shm`, `GOCACHE` in `/dev/shm`, per-run `/usr/bin/time` and logs, and deletion of the Septim tree at the end.
  `jq` is now installed on Septim.
- Report in `docs/research/gate/septim-gate-bench.md`: wall, user and sys time, average cores used, failures with cause, and the count of packages answered `(cached)` per run.

## Runs (exactly seven, each on a fresh tree)

"All cores" means `-p=16` with `GOMAXPROCS` unset.

1. tier1 cold, all cores.
2. tier1 with a warm build cache from run 1 and `-count=1`, all cores.
3. As run 2, at `-p=4` and `GOMAXPROCS=4`.
4. tier1 cold, all cores, split into three timed steps: `go vet ./...` alone, test compilation alone (`go test -count=1 -run '^$'` over the same packages), then the full test run.
5. tier1 with a warm build cache and `-count=1` after a one-line change to a comment-free line in a package many others import, such as adding a blank exported constant, so the rebuild matches a real gate run; all cores.
6. tier2 cold, all cores.
7. tier2 with a warm build cache and `-count=1`, all cores.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-29): Tier0 added, cap nine runs

Decision: Run 8: tier0 cold, all cores. Run 9: tier0 with a warm build cache and -count=1, all cores. The cap rises from seven runs to nine, and the report gives the tree transfer time beside them.

Rationale: Operator, 2026-11-29: tier0 is measured too, since the tree is sent to Septim anyway and every tier may run there.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
