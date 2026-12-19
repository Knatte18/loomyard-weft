```yaml
lens: fix-claims
outcome: reported
```

Task: check the fix-claims lens, meaning every claim about the code that the fix added or rewrote, against HEAD.

**1. [LOW] D3's tier0 check says the scoped report shows 0 today, but it shows no figure yet.**
- Changed text: D3, "each package's tier0 `git_calls` in `lym gate report --slug test-cut-webster`'s `package_costs` stays 0, as both packages' tier0 rows show today." The same claim sits in the reworded D3 acceptance criterion.
- What is wrong: the 0 comes from the report run without `--slug`. With `--slug test-cut-webster`, both packages' tier0 rows have no `latest` yet. D9's rationale, which this fix also rewrote, says exactly that ("with `--slug test-cut-webster` it showed no latest cost yet").
- Evidence: unscoped `lym gate report` gives `webstercli` tier0 `latest.git_calls` 0 (septim, 15:22) and `websterengine` tier0 0 (septim, 14:29). With `--slug test-cut-webster`, the webster rows carry only tier2 baselines and no `latest`.
- Suggested wording: "as the hub-wide tier0 rows show today."

**2. [LOW] D9's rationale calls the newest cost "this machine's", but one of its figures was measured on another host.**
- Changed text: D9 rationale, "`package_costs[].latest` is the newest record of any slug on this machine".
- What is wrong: the `websterengine` tier1 latest (1936) carries `host: neve`, while the other rows carry septim. So the newest cost can come from a record of another host.
- Evidence: unscoped report row `{"package":".../websterengine","tier":1,"latest":{"git_calls":1936,...,"host":"neve"}}`.
- Suggested wording: "the newest of the records the report reads, of any slug or host."

**Claims checked that hold:**
- `splitPatterns` passes each value through unchanged.
- `go list internal/websterengine` answers "package internal/websterengine is not in std".
- `requireSameTags` runs in `redundancy.go:225` before measuring, and the report header names `integration,tmux`.
- The default tags are `tier0,tier1,tier2`, and `tierSelection` ignores non-tier tags and falls back to tier0.
- The stderr line is `redundancy: %s (%d tests)`.
- Both `runnerMasterStarter` adapters return `*shuttleengine.Run`.
- `webster-shed.md` lists `runFakeStarter`, `runFakeHandle`, `erroringStarter`, `recordingStopper` and `gateFake`'s `verify`, `readLog` and `changedPaths` seams as stand-ins, and `outcome`, `head`, `recordPreFix` and `commitLog` as the module's own.
- `realMasterStarter` is in `package websterengine_test`, the same package as the external rig.
- `verifytree.Verify` exists.
- `gitwrapNewScratchRepo` is defined in `gitwrap_test.go`.
- The six named tests are all `package websterengine`.
- `webstergeom_test.go` and `planbaseline_test.go` build a `Geometry` without `Git`.
- `PATTERN-test-stand-ins.md` has a `## Standing fakes` section.
- The tier2 baselines are 1870 and 2322.

I created no throwaway repositories.

Tool calls:
1. Package clauses of `runlevel_test.go`, `webstergeom_test.go` and `planbaseline_test.go`, the Geometry sites, the Standing fakes heading and the `gitwrapNewScratchRepo` definition. My context had not read them.
2. `lym gate report` with and without `--slug`, filtered for the webster rows. My context had no report output.
3. `lym gate report` unscoped again, to read the `latest` field, which the first filter had wrongly mapped.
4. `go list internal/websterengine`, to check the claimed "not in std" answer, which nobody had verified.
