```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed changes that the fix carried out as proposed (F19, F20).

1. MEDIUM. Changed text: `_lym/plan/17-batten-cut.md` step 3, "into `rig_test.go` when a `tier0` test uses it (the test files carry no build tag that would hide it from the `tier1` flows)".
   - Summary: the parenthetical, taken over from the F20 proposal, is false as stated, because one of the package's test files carries a build tag.
   - Evidence: `grep -l '^//go:build' internal/battencli/*_test.go` returns `internal/battencli/deploy_integration_test.go`.
   - The intended fact is narrower: `rig_test.go` carries no tag (card 14 creates it "`untagged`"). The move rule itself still works, so only the sentence needs to name `rig_test.go`.

I built no breaking case for the rest of the F19 and F20 proposals:
- The `closesWindowAt` and `pastOpenWindow` rows match `window.go:114-139`.
- The two-reader `HubSlots` case matches the driver filter at `dobbyreads.go:130`.
- `fakeOwners` does appear in the kept flow files `beamflow_integration_test.go` and `createflow_integration_test.go`.

Tool calls:
- One `grep -c fakeOwners` over the beamflow, createflow and catchupflow files: my context held only per-file counts for a combined pattern, not for `fakeOwners` alone.
