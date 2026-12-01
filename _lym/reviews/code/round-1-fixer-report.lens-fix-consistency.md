```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set's agreement with its surroundings (fix-consistency lens).

No findings.

- `doc.go` lines 246–253 already describe the arbiter and unsettled-halt stalls, their awake-time counting and the severe post under full. All of that agrees with the changed `stopstall.go`, `template.yaml` and `role-autonomy.md`.
- The `StallState.Key` doc in `severe.go` matches the new `unsettled-%s-%d-%d` format in `stopstall.go`. Nothing else in the repo names the old key shape.
- `LiveStrandsOf` has a single non-test caller, `ArbiterStrandLive`, which now passes an empty slug for a batten run. The new doc comments in `livestrands.go` and `dobbynotice.go` agree with that.
- One thing is slightly stale: the `doc.go` stall list never says that a stamped halt survives a failed arbiter read (F2). It is a detail the doc did not cover before, so I don't count it as a finding.

Tool calls:
1. `grep` across `*.go`, `*.md` and `*.yaml` for the key format, `LiveStrandsOf(` and `halt_chase_min`. My context lacked the sibling references outside the changed files.
2. `Read` of `internal/dobbyengine/doc.go` lines 236–257, to compare the stall description with the change. `doc.go` was not in my context.

I created no throwaway repositories.
