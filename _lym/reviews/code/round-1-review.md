---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/restorebytes/measure.go#runStage
    summary: The stage child gets TMPDIR set to <runDir>/tmp, a directory below the process run directory that is neither a run nor a session directory, which PATTERN-lym-files' Temp root rule forbids.
    fix: "Hand the restore a lymtemp session directory as its temp directory. In internal/machinecli/restorebytes.go#restoreRequest, open the root with lymtemp.ProcessRoot(). Then create the temp directory with lymtemp.SessionDir(root.Path(), runDir), where runDir is the absolute run directory MkdirTemp just made; its life bounds the session directory's. Add a TempDir field to restorebytes.Request and pass that path in. In runStage, drop the os.Mkdir of filepath.Join(req.RunDir, tempDirName) and the tempDirName constant. Set TMPDIR=req.TempDir and add req.TempDir to the writable list given to req.Stage. Update the Request field docs and the package doc line that places the temp directory in the measurement's own directory."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/restorebytes/stage.go#RunStage
    summary: The restore's tent grants read and exec on / so the restore, which runs project-defined code such as a checkout's MSBuild restore targets, can read lym's credential directory; PATTERN-tent-exits says no lym credential is readable in a tent.
    fix: "Replace the rule {Path: \"/\", Access: exec} with read-exec rules that leave out lym's credential directory. Grant every entry of / except the directory that holds the user's home. Inside the home, grant every entry except .local, then every entry of .local except state, and every entry of .local/state except lym. Inside .local/state/lym, grant every entry except lym-credentials. tenter's ResolvePathGrants with a Grant carrying except does one such level at a time; nest it per level, or list the entries with os.ReadDir. Also leave out the other paths the PATTERN-tent-exits Credentials section probes: gh's hosts.yml and fnm's npmrc files. Read the credential directory's path from where lym resolves it rather than spelling it again. Unverified: the exact lymdirs or githubclient symbol that names that directory, which this review did not find. Then state in restorebytes/doc.go that the restore reads every path but lym's credentials."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/restorebytes/measure.go#Measure
    summary: The events file lies in req.RunDir, which the stage grants the restore write on, so the restore can truncate or rewrite the events the figure is read from.
    fix: "Keep the events file out of every directory the restore may write. Add an EventsPath field to restorebytes.Request. In internal/machinecli/restorebytes.go#restoreRequest, set it to a file in a second lymtemp.MkdirTemp(\"restore-bytes-events-\") directory, which is never passed to the stage. In Measure, create that path in place of filepath.Join(req.RunDir, eventsFileName) and drop eventsFileName. Update the RunDir field doc, which says the events file lies in it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: docs/benchmarks/cold-restore-bytes.md:51
    summary: The claim that the node count does not change NuGet's tunnels has no measurement behind it. docs/tenter-network.md records tented multi-node .NET restores opening up to 16 tunnels to api.nuget.org, about 31 KB, against the 2 to 5 tunnels the -m:1 runs measured.
    fix: "Drop the sentence at line 51 and the same claim in the change description's design decisions. In its place, state that the C# figures come from a one-node restore, which an agent's tented restore does not run. Cite docs/tenter-network.md's observation of up to 16 parallel tunnels of about 1.9 KB each, about 31 KB, as the multi-node case. Raise the C# row of the proposal table to cover the larger of the two by the report's own rule: four times 31 KB rounds up to 131 072, so the figure stays, and the table says what it rests on."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/restorebytes/doc.go:22
    summary: The restore's tent starts no network namespace, so its UDP, DNS included, reaches the network outside the proxy and is not counted. Neither the package doc nor the report says this, though both present the figure as what the restore sent.
    fix: "In internal/restorebytes/doc.go, after the line on TCP, add that the stage fences TCP alone. With no network namespace, the restore's UDP, DNS lookups included, reaches the host's network directly and is not counted. In docs/benchmarks/cold-restore-bytes.md's Method, say the same: sent bytes are the bytes tunnelled over TCP through the proxy, and UDP was neither fenced nor counted."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: docs/benchmarks/cold-restore-bytes.md:24
    summary: The agent home row claims to be the real home as an agent's start sees it. An agent's tented start sees a private home holding only its granted paths, so the measured restore read user config an agent never sees, such as ~/.npmrc and ~/.nuget/NuGet/NuGet.Config.
    fix: "Reword the bullet to name the row the real home of the machine's user. Say that it differs from an agent's start: the agent sees a private home that holds only the policy's grants beneath it, among them ~/go/pkg/mod/cache/download and ~/.nuget/packages, read-only. The real home also exposes user config files such as ~/.npmrc and ~/.nuget/NuGet/NuGet.Config. Rename the Home column's value agent to real in the results table."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/tenter-network.md:126
    summary: The budget section still says a restore that must download a package was not measured, which the new report now measures.
    fix: "Replace that sentence with one pointing at docs/benchmarks/cold-restore-bytes.md, which measured cold restores that download every package and found the largest, Go's, at 163 239 bytes."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/restorebytes/events.go#SummarizeEvents
    summary: Sent sums only close events. The heads of refused requests, and of tunnels refused after admission when a resolve or dial fails, count against session_bytes but carry no bytes in their refused event, so Sent can come out below what the budget counted.
    fix: "Count each refused event in a new Summary field Refused, an int with JSON key refused_requests. Print it in the envelope in internal/machinecli/restorebytes.go#runRestoreBytes. Document on Summary.Sent that it excludes the heads of refused requests, which session_bytes also counts. Add a refused line to the TwoHostsAndABudget row of events_test.go, with the tenter shape: event, conn, target and reason."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: docs/benchmarks/cold-restore-bytes.md:68
    summary: The Reproducing section does not reproduce every row. The empty-home dotnet rows needed dotnet's NuGet migration run unconfined first, and the loomyard row's call is missing.
    fix: "Under Reproducing, add the line lym machine restore-bytes --language go <clone of loomyard>. For the empty home, add the step the Method section names for dotnet: run dotnet's one-time NuGet migration unconfined with HOME=<empty directory> before the measured call. Give the command that was run for it; unverified, since the report does not name it."
  - id: F10
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: docs/benchmarks/cold-restore-bytes.md:32
    summary: Plan point 3 asks for each run on the hub's gate host. The report names the machine neve but not whether neve is the gate host of lyt, cs and sbone.
    fix: "State on the machine line that neve is the gate host of the lyt, cs and sbone hubs, and how that was read, such as each hub's beam.gate_host. Where it is not, name the departure."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/restorebytes/stage.go#RunStage
    summary: When the verb's context is cancelled, exec.CommandContext kills only the stage, and the restore it started is orphaned. It keeps writing the checkout after Measure returns, and nothing waits on it.
    fix: "Make the restore die with the stage. stage.go builds on every platform, so put the change in a new stage_linux.go helper, with a no-op stage_other.go. The helper sets cmd.SysProcAttr = &syscall.SysProcAttr{Pdeathsig: syscall.SIGKILL} on the restore's exec.Cmd before RunStage starts it. Unverified: whether Pdeathsig fires reliably when the stage's starting thread differs from the dying one; tenter's restriction runs on all threads, but Go may run the start on any OS thread, so lock the OS thread around the start."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/restorebytes/stage.go#RunStage
    summary: Every RestrictWithTCPFence failure gets the way forward to run on a kernel of 7.1 or later. The verb already passed CheckKernel, so the likely cause is a rule path that cannot be opened, which the text misnames.
    fix: "Change the way forward to: way forward: check that the checkout and the measurement's directories exist and are readable, then run the verb again; on a kernel older than Linux 7.1, boot a newer one. The wrapped tenter error already names the failing path."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/machinecli/restorebytes.go#runRestoreBytes
    summary: A language row that does not exist is refused as naming no restore command. In restoreRequest, any os.Stat error, permission denied included, is reported as no directory and the error is dropped.
    fix: "In runRestoreBytes, give a missing row its own text: the language row %q does not exist; way forward: name one of <restoreRows>. In restoreRequest, split the Stat check. On a Stat error, wrap it: resolve the checkout %s: %w; way forward: name a readable fresh checkout of the project. Keep the no-directory text for a path that is not a directory."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/restorebytes/events.go#BudgetEvent
    summary: The doc says Host is empty for a budget that is not per host, but tenter's new_hosts budget event carries the host it names.
    fix: "Change the second doc line to: Host names the host of a host_bytes budget and the first host past a new_hosts budget, and is empty for any other."
---

### [BLOCKING] The restore's TMPDIR is no run or session directory

**Location:** `internal/restorebytes/measure.go#runStage`

**Issue:** `runStage` sets `TMPDIR=<runDir>/tmp`.
`runDir` comes from `lymtemp.MkdirTemp`, so it is a directory below the process run directory.
PATTERN-lym-files' Temp root rule says no code hands a child a `TMPDIR` that is not a run directory or a session directory.
The stage is the lym binary started again.
`resolveRootPath` adopts a parent's root only when the temp directory is itself a run or session directory, so this stage builds a nested `lym-<uid>` root inside the restore's temp directory.

### [BLOCKING] The restore's tent can read lym's credentials

**Location:** `internal/restorebytes/stage.go#RunStage`

**Issue:** The stage's first rule grants `exec` on `/`, and tenter maps `exec` to read and execute.
That reaches the `lym-credentials` directory under the per-user lym state directory, which holds lym's GitHub and Slack tokens.
The restore runs code the checkout chooses: `dotnet restore` evaluates the project's MSBuild files and their restore targets.
The doc, the verb's help and the report all call this "a tent of its own".
PATTERN-tent-exits' Credentials rule says no lym credential is readable in a tent, and a start refuses a tent able to read one.
The UDP half of the same tent is F5.

### [MEDIUM] The events file is writable by the measured restore

**Location:** `internal/restorebytes/measure.go#Measure`

**Issue:** `Measure` creates `events.jsonl` in `req.RunDir`, and `runStage` passes `req.RunDir` to the stage as writable.
The restore can therefore truncate or rewrite the record the figure is summed from.
tenter's own `ProtectedFiles` keeps the events file out of every write grant for the same reason.

### [MEDIUM] The node-count claim is unmeasured and contradicted

**Location:** `docs/benchmarks/cold-restore-bytes.md:51`

**Issue:** The report and the change description say NuGet's download runs in the solution's one restore task in either mode, so the node count does not change its tunnels.
No figure backs it: the multi-node restore hung in the stage and was not measured.
`docs/tenter-network.md` records tented multi-node .NET restores on 2026-12-18 and 2026-12-19 opening up to 16 tunnels to `api.nuget.org` at once, about 1.9 KB each.
That is about 31 KB, against the 2 to 5 tunnels and 20 511 bytes the `-m:1` runs measured.
Agents' own restores do not pass `-m:1`, so the C# figure is measured on a path agents do not take.

### [MEDIUM] UDP is outside the fence and the figure, unstated

**Location:** `internal/restorebytes/doc.go:22`

**Issue:** `RestrictWithTCPFence` confines TCP alone, and the stage starts no network namespace.
tenter's `ContractOf` doc says that without the namespaces layer the program runs on the host's network, with UDP to the host and the internet open.
The package doc says every TCP byte is counted, which is true.
Neither it nor the report says that UDP, DNS included, is neither fenced nor counted, while the report presents its figure as what each restore sent.

### [MEDIUM] The agent home row is not what an agent's start sees

**Location:** `docs/benchmarks/cold-restore-bytes.md:24`

**Issue:** The report says the agent home is the real home of the machine's user, as an agent's start on this machine sees it.
The shipped policy gives a tented start a private home: an empty tmpfs that holds only the grants beneath the home, at their own paths.
Its own comment says the host's `~/.nuget/NuGet/NuGet.Config` is absent in a session.
The measured restore ran with the whole real home readable, `~/.npmrc` and NuGet's user config included.

### [LOW] tenter-network.md still says a downloading restore was not measured

**Location:** `docs/tenter-network.md:126`

**Issue:** The budget section's sentence that a restore that must download a package was not measured is now stale, since the new report measures one per language.

### [LOW] Sent leaves out refused heads that session_bytes counts

**Location:** `internal/restorebytes/events.go#SummarizeEvents`

**Issue:** tenter's proxy charges a refused request's head to `session_bytes`, and so too a tunnel's head refused after admission when its resolve or dial fails.
It writes only a `refused` event for each, with no byte field.
`SummarizeEvents` sums `close` events alone, so `Sent` can sit below what the budget counted, and nothing in the result shows that it does.

### [LOW] Reproducing does not reproduce every row

**Location:** `docs/benchmarks/cold-restore-bytes.md:68`

**Issue:** Run with only the `HOME=<empty directory>` prefix, the dotnet call skips the unconfined NuGet migration the Method section says ran first.
The loomyard Go row has no call.

### [LOW] The gate host is not named

**Location:** `docs/benchmarks/cold-restore-bytes.md:32`

**Issue:** Plan point 3 asks for each run on the hub's gate host.
The report names the machine `neve` but never says it is the gate host of `lyt`, `cs` and `sbone`.

### [LOW] A cancelled measurement orphans the restore

**Location:** `internal/restorebytes/stage.go#RunStage`

**Issue:** `exec.CommandContext` in `runStage` kills the stage alone.
The restore the stage started has no death signal and no process group, so it outlives the verb, writing the checkout after the proxy has shut down, and nothing reaps it.
That goes against the Reap children rule of PATTERN-child-processes.

### [LOW] The confinement failure names the wrong way forward

**Location:** `internal/restorebytes/stage.go#RunStage`

**Issue:** By the time the stage confines itself, the verb has already passed `CheckKernel`.
A failure there most likely comes from a rule path that cannot be opened.
The text still tells the operator to boot a kernel of 7.1 or later.

### [LOW] Two refusals misreport their cause

**Location:** `internal/machinecli/restorebytes.go#runRestoreBytes`

**Issue:** A row name that does not exist, such as a typo, is refused as a row that names no restore command.
In `restoreRequest`, a checkout that `os.Stat` cannot read is called no directory, and the Stat error is dropped.

### [NIT] BudgetEvent's Host doc misses new_hosts

**Location:** `internal/restorebytes/events.go#BudgetEvent`

**Issue:** tenter's `admitTunnel` writes the `new_hosts` event with the first host past the budget, so `Host` is set for a budget the doc says leaves it empty.

## Rejected

- The affected-set lens's F4, that the `machine` exclusion reason in `cmd/lym/sandbox_coverage_test.go` should name `restore-bytes`: the reason explains the module's exclusion and is no enumeration. It already omits `release`, and the exclusion still holds.
- The handler's own doubt that `TheStageConnectsToNoOtherPort` passes on any exit 1: its paired row `TheStageConnectsToItsOwnPort` runs the same bash command under the stage and differs only in `--port`, so the exit 1 comes from the fence.

## Focus verdicts

- **Starting from inside a tent or by an agent.** Not a defect.
  The hidden stage only adds restrictions on top of the caller's: `--write` and `--port` narrow what it grants and widen nothing.
  Inside an agent's tent, `restore-bytes` runs its proxy in that tent's network namespace, which has no outside network, so it reaches nothing new.
  Unlike the release verbs, it holds no trust root, so it needs no refusal inside a tent.
  Plan point 2 holds: no hub's `_tenter/` is read or written, and no approval is asked.
- **Proxy and environment against a tented start.** The env keep list, the proxy variables and the budgets other than `daily_bytes` come from the shipped policy through tenter's own `ProgramEnvironment` and `ExpandEnvSet`, as a tented start's do.
  The variables inherited from `os.Environ()` pass the same keep list an agent start applies.
  The trusted routes are left out, which no restore uses.
  The home is the gap, filed as F6.
- **Events.** The event and field names match tenter's `EventWriter`.
  `close` carries the CONNECT head plus the tunnelled bytes.
  `Shutdown` waits for every connection's last event, so no tunnel goes without its `close`.
  The test rows use the real shapes.
  The refused-head gap is F8.
- **Run directory lifecycle.** The directory is made by `lymtemp.MkdirTemp` inside the process run directory.
  lym's `main` removes it on normal exit and the sweep after a kill, so the doc's claim that it goes with the process holds.
  A failed restore, a Measure error and a passed budget each report through the envelope; the orphan on cancel is F11.
- **`RowTentSettings`.** Hub starts pass `lymdirs.AgentCacheRoot(home)` and the hub's cache as before, so they stay identical.
  The refusal text for a link beneath the root still reads true for a run directory.
- **Tests.** `TestSummarizeEvents_SumsTunnelsPerHost` is tier0 and `TestRestoreBytes_MeasuresAConfinedRestore` tier1, beside the package's other `lymbin` tier1 test.
  Both are table tests and check what their names say.
  No enumeration of verbs, help text or docs was found that the new verbs leave wrong.
