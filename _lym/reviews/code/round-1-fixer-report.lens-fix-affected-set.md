```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the review findings' set searches and check that the fix covers every member.

**Findings left unchecked:** F4, F6 and F8 got no rerun search; each names single sites, which I compared from context only. The `.lym/gate/detach/*/*/stdout` half of F1's sources was not searched.

1. **MEDIUM**: `docs/research/dotnet-clr-crash-cause.md`, "Result in short", the `Strongest candidate` bullet (F3's set of crash-report claims).
   - **Summary:** It still says "The resulting burst of concurrent exceptions sometimes trips a runtime fault in .NET 10.0.15" as the mechanism.
   - **Evidence:** The rewritten text says "No report shows the faulting code, and two of the three show the check before or outside its lookups' exception path". The candidate section was weakened to "the check's concurrent work, its failing lookups above all", but this twin was left as it was.

2. **LOW**: the same file, the "What changed around 2026-12-06" table (F5's set of environment changes).
   - **Summary:** `bf54a3bdd` (2026-12-06 16:35 UTC) is missing. It changes what every farm run's mount namespace holds, in the middle of the crash window.
   - **Evidence:** Its message says "`PrepareRunNamespace` covers each one that exists with a tmpfs holding a copy of every regular file in it", and `DefaultMountSteps` copies `/etc/ssh/ssh_config.d`. It plausibly has no bearing on `dotnet`, but neither the row nor a "none found" says so.

The F1 counts hold. 20:10 has two crashes, 20:17 has three, and 20:14 has one crash quoted twice (its other two failing repeats show no CLR error). That gives 25 farm and 2 Neve crashes. No old figure (24, 22 or 165 as a count) remains in the study, the index entry or the summary.

Tool calls:
- Per-log crash and failure counts: my context had `grep -c` totals, not failing repeats per log.
- Grep for old figures and phrases in the three changed files: to check the edited text on disk for leftovers.
- `git log` over farm and .NET paths for 12-05 to 12-08: my context held only the commits the review named.
- The 20:14 log's run and error lines: its three failing repeats against one counted crash were not in context.
- `git show bf54a3bdd 9a0861673`: their content was not in context.
