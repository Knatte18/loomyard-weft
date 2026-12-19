```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside its touched lines.

**Per change, the set found:**
- **`langtable.Tent.Restore` and the `tent.restore` key.** Readers are `machinecli/restorebytes.go` (lookup, envelope, `restoreRows`) and `langtable_test.go` (shipped pins and the parse refusal). `docs/languages.md` "The tent group" and the doc comments in `langtable/doc.go` and `tent.go` describe it. All covered.
- **`tenting.RowTentSettings`, split out of `tentSettings`.** Callers are `tentSettings` (`agentcache.go:106`, reached from `tenting.go:419` and `agentcache.go:65`) and `machinecli/restorebytes.go:150`. The hub path passes `lymdirs.AgentCacheRoot(home)` as before, so hub starts are unchanged. Covered. The refusal texts in `ensureBeneath` still name the agent-cache root and an operator re-approval for a run directory under lym's temp root. That is unreachable in practice on a freshly made run directory, so no finding.
- **`tenting.ShippedAgentPolicy`.** Its one caller is `machinecli/restorebytes.go:162`. The package doc line was added. Covered.
- **New verb `lym machine restore-bytes` and hidden `restore-bytes-stage`.** `cli.go` Long text, `doc.go`, `docs/overview.md`'s machinecli and restorebytes lines, and `cmd/lym/main_test.go`'s run-command pins (a sample, not an enumeration) are covered. `cmd/lym/sandbox_coverage_test.go`'s `machine` exclusion reason is not updated (F4).
- **The measurement's environment: `TMPDIR` handed to the stage child.** PATTERN-lym-files Temp root governs it, and the diff breaks it (F1).
- **The measured restore's tent.** PATTERN-tent-exits Network and Credentials describe what a tent may reach. The diff calls this a tent but admits more (F2).
- **The dotnet row's restore at `-m:1`, the C# figures and the proposed budgets.** `docs/tenter-network.md` "What the block bounds" states the basis of `session_bytes` from tented .NET restores. It is left stale and contradicts the report (F3).
- **The new report `docs/benchmarks/cold-restore-bytes.md`.** `docs/benchmarks/` has no index file, and README.md:245 describes the directory generally. Nothing is forced.
- **Commit messages.** The three commits carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for a non-bugfix. The departures from the record are judged under the scope lens.
- **Declared PATTERN changes.** None are declared and none are landed. Stencils: none changed.

**Findings:**

F1 — BLOCKING, design. `internal/restorebytes/measure.go:1013-1025` (`runStage`).
The diff hands the stage child `TMPDIR=&lt;runDir&gt;/tmp`. `runDir` comes from `lymtemp.MkdirTemp` (`machinecli/restorebytes.go:146`), so it is a directory *below* the process run directory, not a run or session directory itself. PATTERN-lym-files Temp root says: "No code hands a child a `TMPDIR` that is not a run directory or a session directory."
Because of that, the re-executed lym stage cannot take the parent's lym root. `resolveRootPath` (`internal/lymtemp/root.go:63-66`) only adopts a root when tempDir is itself a run or session directory. The stage would make a nested `lym-&lt;uid&gt;` root inside the restore's temp directory.
Evidence: pattern/PATTERN-lym-files.md, Temp root bullet "A process takes a lym root as its own…"; `root.go:63-66`.
Fix: hand the child a run or session directory, for example a `lymtemp.SessionDir` owned by the checkout or run directory. Otherwise record a departure in PATTERN-lym-files.

F2 — BLOCKING, design. `internal/restorebytes/stage.go:1072-1079` (`RunStage` rules).
The diff and the report call the measured restore "a tent of its own", but its rules grant read and exec on `/`. That puts `~/.local/state/lym/lym-credentials` within the restore's reach, and the restore runs project-defined code (dotnet restore evaluates the checkout's MSBuild targets). The stage starts no network namespace, so UDP (DNS included) leaves the machine uncounted; tenter's own `ContractOf` doc says so (`tenter/facade.go`).
PATTERN-tent-exits sets two rules: "Reaching the network from a tent: only through tenter's proxy" and "lym's credentials in a tent: none readable … a start refuses a tent able to read" them.
Evidence: pattern/PATTERN-tent-exits.md, the Network and Credentials sections; `stage.go` rule `{Path: "/", Access: GrantAccess([]string{"exec"})}`; `grants.go:23` maps `exec` to `AccessReadExec`.
Fix: grant read from an allowlist that leaves out lym's credential directory, as the shipped policy's grants do. Then either state that UDP is unfenced and outside the figure in `restorebytes/doc.go` and the report, or stop calling the result a tent under that entry and record a departure.

F3 — MEDIUM, consistency. `docs/tenter-network.md:114-127` ("What the block bounds"), left unchanged by the diff.
The section bases `session_bytes` on observed tented .NET restores "opening up to 16 tunnels to `api.nuget.org` at once", about 1.9 KB each, so about 31 KB. It also says a restore that must download a package "was not measured". The new report measures it, but only with `-m:1`, and it shows 2 to 5 tunnels and at most 20 511 bytes. The report also claims "the node count does not change its tunnels".
The doc that owns the budget's rationale is now stale ("not measured"). It also conflicts with the report's single-node figure and its unmeasured node-count claim: 16 tunnels × 1.9 KB is about 31 KB, more than the reported C# maximum.
Evidence: `docs/tenter-network.md:116-127`; `docs/benchmarks/cold-restore-bytes.md:41-42,51`.
Fix: update the section to cite the report, and reconcile the 16-tunnel observation with the `-m:1` figure in the report, or measure a multi-node restore.

F4 — LOW, consistency. `cmd/lym/sandbox_coverage_test.go:62-64`, the `machine` exclusion `Why`.
The reason lists what `name`, `start` and `setup` do that no sandbox scenario may do. It does not name the new `restore-bytes`, which runs a restore with internet reach and builds a proxy.
The exclusion still holds, but its stated reason no longer covers the module's verbs. It already omitted `release`, so this gap predates the diff, and the diff widens it.
Evidence: `sandbox_coverage_test.go:63-64`.
Fix: add `restore-bytes` to the `Why` text.

Tool calls:
1. grep for callers of `tentSettings`, `RowTentSettings`, `ShippedAgentPolicy` and `Tent.Restore`, docs naming the verb, and the `languages.yaml` header: the context lacked the callers outside the diff.
2. `cmd/lym/main_test.go` run-command pins, `TMPDIR=` sites, and the `AudienceInternal` and `machine name` doc mentions: needed to find command enumerations and TMPDIR conventions.
3. `docs/languages.md` tent section and grep of `docs/tenter-network.md` for budget mentions: the docs that describe the changed key and budget were not in context.
4. `docs/tenter-network.md:108-132`: read the budget-rationale section the grep pointed at.
5. `docs/benchmarks` listing and references to it: checked for a benchmarks index the new report would have to join.

No throwaway repositories created.
