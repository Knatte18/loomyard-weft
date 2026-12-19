```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism step by step on one concrete case and checked the end state against the decision's purpose.

**Decisions, the case used, and whether the purpose is met**
- **D1**, `reconcileReportHead` moved to the core: it walks parent merges through `walkParentMerges` and `resolveParentTips`. Under D1's "facts say which read is due next" protocol, the core has to drive a loop of reads. That is doable, and no break was shown. Held.
- **D2**, `refuseMidMerge` and `reconcileReportHead` as listed families: they sit in `gitwrap.go` today. Moving the choice out keeps the read in the wrapper. Held.
- **D3**, deleting `fakeGit` together with D3's criterion that no tier0 test leaves the engine geometry's `Git` field nil: there are tier0 tests that build a `Geometry` and never reach git. Broken (finding 2).
- **D4**, the external rig against the internal tier1 tests: `gitwrap_test.go`, `suspect_test.go`, `reset_integration_test.go`, `verifygate_integration_test.go` and `auditseverity_test.go` each build their own scratch repository and call unexported functions. Broken (finding 3).
- **D5 and D6**, the verify-gate flow: the 16 tier0 tests in `verifygate_test.go` run their scripted closures over `fakeGit`. Without it, the dirty-tree read needs real git, so these tests become tier1 flow steps. Held, but the record does not say this.
- **D7**, the `//lym:seam` marker moving with a folded test. Held.
- **D8**, the builder-call cap counted after the cut. Held.
- **D9**, a whole-package tier1 run followed by reading the newest cost from `lym gate report`: the newest cost is not filtered by slug. Broken (finding 4).
- **D10**, the PATTERN entry. Held.
- **D11**, the `-redundancy -pkg` run as the record writes it. Broken (findings 1a and 1b).

**Findings**

1a. **BLOCKING, design** — D11 (`_lym/discussion/decision-record.md`, D11). The prescribed run refuses before it measures anything.
   - The mode's default tags are `tier0,tier1,tier2` (`cmd/testtiming/redundancy.go:19`).
   - The report's header says `under the tags \`integration,tmux\`` (`docs/benchmarks/test-redundancy.md:3`).
   - A `-pkg` run checks the tags with `requireSameTags` first and refuses with "rerun with -tags integration,tmux, or delete the report to write it whole" (`cmd/testtiming/redundancy.go:229-233`, `cmd/testtiming/splice.go:34-43`).
   - Taking that way forward does not help. `tierSelection` ignores tags that name no tier and falls back to tier0 (`cmd/testtiming/main.go:217-228`), so a run under `integration,tmux` measures tier0 alone, and every new tier1 flow shows as skipped.
   - The other way forward, deleting the report and rewriting it whole, rewrites every package's section, against D11's own purpose.
   - The record leaves this tool fact unresearched. The fix is to state the tags the run uses and how the header mismatch is resolved.

1b. **MEDIUM, design** — D11. The decision names the packages as `internal/websterengine` and the others without `./`. `testtiming` hands each pattern to `go list`, and `go list internal/websterengine` answers "package internal/websterengine is not in std" (checked by running it). The fix is to write the patterns as `./internal/...`.

2. **MEDIUM, consistency** — D3 and its acceptance criterion that no tier0 test leaves the engine geometry's `Git` field nil.
   - Once `fakeGit` is gone, the only non-nil `Git` is the real wrapper, which is the same as nil, or a new stand-in, which D3 forbids.
   - Tier0 tests that build a `Geometry` and never reach git already exist. An example is the `empty` geometry with no `Git` at `internal/websterengine/verifygate_test.go:1115`, and `webstergeom_test.go` and `verifygatereport_test.go` are likely more.
   - Run as written, the criterion forces every such test to tier1, or to a dummy `Git`, which is itself a stand-in.
   - The fix is to narrow the criterion to tier0 tests that reach a git read.

3. **MEDIUM, design** — D4 (one rig per package, in the external package `websterengine_test`) and its criterion of one rig file and no other scratch-repository builder.
   - The internal package `websterengine` has tier1 tests with their own scratch-repository builders that call unexported functions.
   - `gitwrap_test.go` has 90 `gitkit.` references, 16 `gitwrapNewScratchRepo` calls, and direct calls to `reconcileReportHead`, `refuseMidMerge`, `dirty`, `headSHA` and `otherWorktrees`. It holds the kept `TestRepositoryProbes`, which pins the real-git wrapper itself.
   - `suspect_test.go`, `reset_integration_test.go`, `verifygate_integration_test.go` and `auditseverity_test.go` are the same kind.
   - A rig in the external package cannot reach these functions, and `hubforge`'s import of `websterengine` forbids an internal rig. The criterion bans their builders, but the record names no home for the git-wrapper tests: neither a core row nor an external flow covers the wrapper's own return values.
   - The fix is to decide each one: exempt the wrapper's boundary tests, export what they need through `export_test.go`, or state which flow covers them.

4. **MEDIUM, design** — D9 (read `git_calls` from `lym gate report`'s newest cost).
   - `package_costs[].latest` is the hub-wide newest run on this machine and names no worktree. Without `--slug`, the newest `websterengine` or `webstercli` cost can come from another task's run; the record's own open risk names `baseline-stale-branch` touching `webstercli`.
   - I checked this: `lym gate report --slug test-cut-webster` returns `latest: null` for the webster rows, so `--slug` does filter to the slug's records.
   - D9 names no `--slug`, so the figure it prescribes may not measure this run.
   - The fix is to read it with `--slug test-cut-webster`, or to tie each figure to its run through the call's record.

**Tool calls**
1. Tiers and `fakeGit` use in the verify-gate, fixer and run-level tests, plus each internal-package test file's `gitkit`/`hubforge` use and tier. The context had no per-file tier or fixture-builder view.
2. `fakeGit` and `Git:` uses in `verifygate_test.go` and `runlevel_helper_test.go`, and the function list of `gitwrap.go` with the functions `gitwrap_test.go` calls. This showed which unexported functions the internal tier1 tests call directly.
3. `go list` with and without the `./` prefix. This checked D11's package pattern spelling.

I created no throwaway repository.
