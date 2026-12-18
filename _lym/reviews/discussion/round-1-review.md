---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:63
    summary: "D4 asks Codex's `writable_roots` to name the per-hub agent cache, but that setting is a static shipped list that expands only a leading `~/`. A per-hub literal breaks the record's own PATTERN-lym-files constraint, and naming the parent `~/.cache/lym-agent/` breaks D4's bound that no hub reaches another hub's cache."
    fix: "In D4, replace the sentence \"The Codex engine's `writable_roots` name the same per-hub directory in place of the two machine-wide ones\" with a stated mechanism. Example: codexengine's Prepare adds the per-hub agent cache that `internal/lymdirs` builds to the writable roots it hands Codex, beside the records checkout and git dirs it already adds, and `internal/shuttleengine/codexengine/template.yaml` drops `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod` from `writable_roots`. Add the bound that goes with it: a Codex session writes only its own hub's cache. Keep the PATTERN-engine-parity constraint line pointing at D4. Unverified: the exact Prepare function that assembles the roots; `configuredWritableRoots` in `internal/shuttleengine/codexengine/config.go` and the comment at `codexengine.go:387` are where the plan writer starts."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:191
    summary: "The acceptance criteria prescribe test tiers above the lowest that fits, against PATTERN-test-speed, and new tests where an existing table already covers the behaviour, against the test-economy rule. D2's nested `go test` asks for tier 2, which needs a tmux server it does not use. D4's placeholder fill and creation asks for a new tier-1 table test, though `TestForAgent` (tier 0) already holds the rows `CreatesTheGoCachesTheEnvNames` and `AnAccountDirWithoutTheLoginFileFailsAsAnOlderPolicy`. D5 and D6 name no existing test (\"one test\", \"the start test\")."
    fix: "Rewrite these Acceptance-criteria bullets in decision-record.md. D2: a tier-1 test in `internal/tenting`, beside the tier-1 tenter-start tests in `agentpolicy_hub_linux_test.go`; it is a new behaviour, so a new test is admitted. D4: rows of `TestForAgent` in `internal/tenting/tenting_test.go`, tier 0. One row replaces `CreatesTheGoCachesTheEnvNames` and pins the `${agent_cache}` value, its creation and that two hubs differ; one row pins the refusal of a link or outside value. D13: a row of `TestForAgent` beside `AnAccountDirWithoutTheLoginFileFailsAsAnOlderPolicy`, tier 0. D5: rows of `TestForAgent` (session start) and `TestCodeRunConfinement` in `internal/shuttleengine/tenter_test.go` (host-started code run), both tier 0; keep the tier-0 `env.keep` test. D6: the `PATH` rewrite rows at tier 0 in the test of the function that builds the start's `PATH` (see F3 for that site); the npmrc probe as a row of `TestConfinement_CheckProbesReads` in `internal/tenting/probe_test.go`, tier 1. Unverified: that the tent-block values land in `Confinement.Env` where `TestForAgent` can read them; the plan settles the field."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:91
    summary: "D6's PATH rewrite never reaches a tented session. A session or revival pane line sets `PATH=<shim>:\"$PATH\"` (the `outerPathTail` constant in `internal/tenting/paneline.go`), which the pane shell expands at run time, so fnm's `/run/user/...` entry passes into the tent unresolved. Only code runs build `PATH` in lym's process."
    fix: "In D6, name the two places the resolved `PATH` must be built: the code-run `PATH` lym builds from its own environment, and the pane line `Confinement.LineWithEnv` writes, which today appends `outerPathTail`. For the pane line, state whether lym writes the resolved value it computes into the line in place of `\"$PATH\"`, or resolves it in the pane shell. Add the bound: a `PATH` entry added in the pane shell after the line is built is not seen."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:128
    summary: "D10's refusal has no producing site in the record. tenter's `required: true` refusal of an agent start reaches `shuttleengine.refusedStart`, which marks every tenter refusal for operator approval with the way forward \"review and approve it with tenter approve\". The Notes point at `missinglayer.go`, whose only caller is the host git path. The D10 criterion names \"the existing refusal test over tenter's output\", which is no test on this path."
    fix: "In D10, state that `refusedStart` in `internal/shuttleengine/tenter.go` recognises tenter's line opening `tenter: the grants file sets required: true, and a layer is missing:` (tenter v0.12.0 `cli/command.go:571`) and replaces the approval way forward with one naming the layer and `shuttle.tenting`. Replace the Notes line about `internal/tenting/missinglayer.go` with that site. Change the D10 criterion to: a row beside `ARefusedStartStartsNoSession` in `TestRunner_StartsSessionsInTenter`, `internal/shuttleengine/tenter_test.go`, tier 0, asserting the layer and `shuttle.tenting` in the message."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:80
    summary: "D5 drops the TypeScript row's session setting `npm_config_cache=~/.npm/agent-sessions`. Untented sessions read that setting too, and it exists so sessions do not run an `_npx` package an earlier npx left in the host's `~/.npm`. This contradicts D5's rationale that a tent block keeps untented sessions as they are."
    fix: "In D5's TypeScript bullet, replace \"the row's session setting `npm_config_cache=~/.npm/agent-sessions` goes\" with \"the row's session setting `npm_config_cache=~/.npm/agent-sessions` stays for untented sessions; the tent block's value wins in a tented start\". Add how a tent setting overrides a session setting of the same name, which the plan writer otherwise has to infer."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:61
    summary: "D4 moves cache creation into the start's resolution and drops the env.set source. But `Runner.createGoCachesAhead` creates the env.set caches before `engine.Prepare` on launch, open and relaunch, because an engine may name only existing folders as writable. Once env.set holds no cache, it creates nothing, `configuredWritableRoots` drops the missing per-hub root, and a hub's first Codex session gets no writable cache."
    fix: "In D4, after \"Before each start lym creates the cache and each subdirectory its row's tent settings name, in place of creating the directories `env.set` names today\", add that the creation `createGoCachesAhead` in `internal/shuttleengine/tenter.go` runs before an engine's Prepare takes the same new source, so the per-hub cache exists before Codex's writable roots are read."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:65
    summary: "D4's bound, \"a session can plant a build-cache entry or a package\", understates what lands in the per-hub cache. `CARGO_HOME` and `DOTNET_CLI_HOME` are tool homes, not caches. NuGet takes its user home from `DOTNET_CLI_HOME` (the SDK's `NuGet.Common.dll` carries that name), and cargo reads `$CARGO_HOME/config.toml`, so a session can plant a NuGet.Config feed or a cargo `build.rustc-wrapper` that every later tented start of its hub runs."
    fix: "Rewrite D4's Bound: a session can plant a build-cache entry, a package, or a tool config file under a tool home the tent block points into the cache (NuGet's `NuGet.Config` under `DOTNET_CLI_HOME`, cargo's `config.toml` under `CARGO_HOME`). Such a file can add a package feed or name a program, such as cargo's `rustc-wrapper`, that later tented starts and host-started tented code runs of the same hub follow. No other hub and no untented process reads it. Name D5's C# and Rust settings as the source of the tool homes."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:118
    summary: "D9 keeps the budgets without comparing them with a cold restore. The shipped `session_bytes` is 16384 bytes sent per start across untrusted hosts, and every request line and header counts (tenter `docs/network.md`, Budgets). A first cold `npm ci`, `uv sync` or `cargo fetch` in a hub with no host cache likely passes that with headers alone. D9 leaves that fact to a follow-up measurement: a deferred research question."
    fix: "In D9, state the figure the design rests on. Use a count you can make without a tented run: for one sandbox hub per language, the number of packages its lock file names times the request bytes a fetch sends, set against `session_bytes: 16384`. Either raise the shipped `session_bytes` to cover it, with the figure stated, or state in D9's Bound that a hub's first cold restore is refused and halts for the operator. Keep the Open-risks follow-up note for the measured figure."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:152
    summary: "D13's rollout breaks for a hub more than one machine runs. `_tenter/grants.yaml` is tracked in the Bolt checkout, so a copy made on one machine reaches every machine. Approval and lym deploys are per machine. A peer still on the old lym meets a declared `${agent_cache}` placeholder its lym never fills, and tenter refuses a declared placeholder with no value."
    fix: "In D13's Decision, order the copy after every machine that runs the hub has the deploy, and name an approval with `lym tenter approve` on each such machine. Extend the Bound: until a machine is approved, that machine's tented starts of the hub are refused."
  - id: F10
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:183
    summary: "Three Open-risks lines leave facts the C# and Rust rows of D5 rest on to be found later. NuGet's fallback folders are \"read from NuGet's documentation\" with no page named and untried. `~/.nuget/NuGet/NuGet.Config` is \"not shown\", though one read settles it. rustup's reads of `CARGO_HOME` are untried. The Constraint on `FallbackFolderNotFound` rests on a resource string being present, not on an observed restore."
    fix: "Replace the three Open-risks lines with recorded evidence in Constraints. NuGet: name the NuGet docs page for `NUGET_FALLBACK_PACKAGES` and fallback folders and quote that packages found there are used in place and never written. On Neve, `~/.nuget/NuGet/NuGet.Config` lists only the source `nuget.org` and no `packageSourceCredentials`. Since NuGet takes its home from `DOTNET_CLI_HOME` (the string is in `/usr/lib/dotnet/sdk/10.0.116/NuGet.Common.dll`), a tented restore reads its user config beneath the agent cache, not `~/.nuget/NuGet`. Rust: name the rustup book's environment-variables page for `RUSTUP_HOME` and `CARGO_HOME`, and state what it says a proxy in `~/.cargo/bin` reads when `CARGO_HOME` points elsewhere. Unverified: the NuGet and rustup doc wording, which the writer quotes. Reword the `FallbackFolderNotFound` Constraint as what it shows, that the SDK has such an error, or pin it by its documented behaviour."
  - id: F11
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:181
    summary: "D1 and D11 make this task's landing wait on tenter-hub work no entry holds: fixture changes for D4 to D8 and D10, a `size` key in tenter's code, and a release after v0.13.0 whose version is unnamed. Whether this is one landing task or several (ledger Q13) is the parent's call, and only an orch or the operator can ask the tenter hub for the work."
    fix: "For the parent: decide whether this design lands as one task waiting on a tenter release, or is split (for example lym-side D3, D6 to D9, D12 and D13 apart from the fixture-bound parts). Arrange the tenter-side task for the fixture changes, the `size` key and the release. Record the call with `lym loom decision add`, naming the tenter release lym bumps to."
  - id: F12
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:182
    summary: "D5 contradicts the Decided section of board note `trial-step3-rerun-cs-sbone`, which holds that NuGet's http-cache lands in the scratch home and that the host's `~/.nuget/packages` is the read-only package folder. No Added-after-Discussion entry or `Decision for` note answers which wins (ledger Q12)."
    fix: "For the parent: rule whether this design replaces the NuGet decisions of note `trial-step3-rerun-cs-sbone` once it lands, and whether that note's trial reruns against this design's release instead of v0.13.0. Record the call with `lym loom decision add`."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:77
    summary: "D5's C# bullet takes \"the farm row's first-run variables\". The farm row's settings also set `DOTNET_CLI_HOME={home}`, `NUGET_HTTP_CACHE_PATH={temp}/nuget-http` and `NUGET_PLUGINS_CACHE_PATH={temp}/nuget-plugins`. Those use farm placeholders a tent setting does not fill, and two of them clash with D5's own values."
    fix: "In D5's C# bullet, replace \"the farm row's first-run variables\" with the explicit names the tent block takes from the C# farm settings in `internal/langtable/languages.yaml`: the `DOTNET_*` flags with literal values (`DOTNET_CLI_TELEMETRY_OPTOUT=1` and the rest of that group). State that the `{home}` and `{temp}` entries are not taken, and that `NUGET_PLUGINS_CACHE_PATH` goes beneath the agent cache or is left out."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:61
    summary: "D4 creates \"each subdirectory its row's tent settings name\", but tent settings include non-paths (`GOTOOLCHAIN=local`) and host paths (`NUGET_FALLBACK_PACKAGES`). Creating a host path would defeat D5's set-only-when-it-exists rule. The check also refuses a link only at the cache root, so a session can swap a subdirectory for a dangling link and break its hub's later starts with no stated bound."
    fix: "In D4, say lym creates only the tent-setting values that open with `{agent_cache}`, beneath the cache. Then either extend the link refusal to those subdirectories, or add to D4's Bound that a subdirectory a session replaced with a link fails that hub's later starts until it is removed."
  - id: F15
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:130
    summary: "D10's Bound omits two ways past `required: true`. tenter's own refusal tells the operator to \"drop required: true and approve again\", and D13's old-copy check keys only on `agent_cache`, so such a copy passes every lym check. tenter also passes `required: true` for a start it takes as nested inside a foreign user-namespace sandbox (tenter `docs/nested-starts.md`, What the two conditions do not prove)."
    fix: "In D10's Bound, add: a copy approved without `required: true` starts without the missing layer, and lym does not refuse it. Alternatively, D13's check also refuses an approved copy without `required: true`, naming the copy and `lym tenter approve`. Also add: a start tenter takes as nested inside a non-tenter sandbox gets that sandbox's namespaces, not a refusal."
  - id: F16
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:94
    summary: "D6's npmrc probe covers only each Node install's global `etc/npmrc`. npm also reads its builtin config file in the npm package root (`lib/node_modules/npm/npmrc`), which lies under the same `exec` grant and is not probed."
    fix: "In D6, extend the probe to each granted Node install's `lib/node_modules/npm/npmrc` beside `etc/npmrc`. Alternatively, add to D6's Bound that a token in npm's builtin config file stays readable."
  - id: F17
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:12
    summary: "Scope In lists \"its twin in tenter's lym-agent fixture\", which reads as this run editing the tenter repository. D1 says those changes land in tenter's own release first and that this change takes the fixture into lym's copy."
    fix: "In Scope In, replace \"The shipped agent policy `internal/tenting/agentpolicy/grants.yaml` and its twin in tenter's lym-agent fixture.\" with \"The shipped agent policy `internal/tenting/agentpolicy/grants.yaml`, taken from tenter's lym-agent fixture at the release D1 names.\". Add to Scope Out: \"tenter's fixture and code changes of D1 and D11, which the tenter hub makes\"."
  - id: F18
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:92
    summary: "D6 states that link resolution turns fnm's `/run/user/<uid>/fnm_multishells/<id>/bin` into the Node install's `bin`, but gives no observed result or pin. On Neve, `readlink -f` of that entry gives `~/.local/share/fnm/node-versions/v22.24.0/installation/bin`, by way of the link `/run/user/1000/fnm_multishells/<id>` → `~/.local/share/fnm/aliases/default`."
    fix: "In D6, after the fnm sentence, add the observed result: on Neve, `readlink -f /run/user/1000/fnm_multishells/<id>/bin` gives `~/.local/share/fnm/node-versions/v22.24.0/installation/bin`, through the links `fnm_multishells/<id>` → `~/.local/share/fnm/aliases/default` → the install."
  - id: F19
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:199
    summary: "No acceptance criterion checks that the shipped policy sets `required: true`. D10's criterion checks only the refusal message, and D1's equality test compares lym's copy with tenter's, not the value. D11 has a Review bullet for its sizes; D10 has none."
    fix: "Add to the D10 criterion: \"Review: both policy copies set `required: true`.\""
  - id: F20
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:38
    summary: "D2's title says a nested start writes only its own temporary directory and the agent cache. Inside a tent, `startTempDir` takes the caller's `TMPDIR` only when it lies directly under lym's temp root. tenter v0.13.0's nested `TMPDIR` lies under `/tmp`, so a nested lym makes its session directory and the `${account_dir}` stand-in under lym's temp root through the `lym-temp` grant. D12's criterion also calls tenter's `TMPDIR` the replacement for lym's, though tenter sets it only for nested starts."
    fix: "Retitle D2 \"A nested start's tools write only its own temporary directory and the hub's agent cache\", and add that lym's own writes stay under its temp root through the `lym-temp` grant, as D4 says. In the D12 criterion, say `docs/overview.md` names tenter's `TMPDIR` for a nested start."
  - id: F21
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:186
    summary: "Ledger Q13 is open for the parent as \"one landing task or several, and filing the restore-measurement note\", but the record's Open risks carry only the note. The plan writer never reads the support log, so half the open question is invisible to it."
    fix: "Add an Open-risks line: \"Question for the parent: does this design land as one task or several (ledger Q13)?\" Keep the follow-up-note line."
---

The record carries the study's findings through to concrete grants, and most mechanisms check out against tenter v0.12.0's docs and the board. What blocks it: the Codex half of D4 has no mechanism that keeps the per-hub bound without breaking PATTERN-lym-files, and the acceptance criteria prescribe tiers and new tests that PATTERN-test-speed and the test-economy rule refuse. Several MEDIUM findings show the record's mechanisms meeting existing code it does not name: the pane-line `PATH`, `refusedStart`, `createGoCachesAhead` and the TypeScript session setting.

Focus verdicts not carried by a finding:

- Run limits (focus 5): no Decision asks the run to change its board entry, file or promote a task, write hub-wide config or write `_tenter/`. D13 gives the copy and the approval to the operator, D9 drops the measurement, and the follow-up note goes to the parent. The questions routed to the parent are F11 and F12; the record's own choices are not routed there.
- D2's `TMPDIR` fact is pinned to the Goal of tenter's task `nested-start-private-tmp-dir`, which reads "it sets `TMPDIR` in the program's environment to that directory, whatever `env` keeps or sets". That is a dependency already in Open risks, not an unpinned fact.
- D3's no-rule-for-a-missing-path claim holds (tenter `grants-file.md`: "A path that does not exist on the machine gets no rule").

### [BLOCKING] Codex writable roots cannot name a per-hub cache

**Location:** `_lym/discussion/decision-record.md:63`

**Issue:** `writable_roots` in `internal/shuttleengine/codexengine/template.yaml:7` is a static list. `configuredWritableRoots` (`config.go:196-202`) expands only `~/`. D4 states no mechanism, and both literal readings break either the record's PATTERN-lym-files constraint or D4's per-hub bound. Three lenses reached this independently.

### [BLOCKING] Acceptance criteria break the tier rule and the test-economy rule

**Location:** `_lym/discussion/decision-record.md:191`

**Issue:** Tier 2 needs a real tmux server (PATTERN-test-speed's tier table), and the nested `go test` needs none. `TestForAgent` (`internal/tenting/tenting_test.go:347`, tier 0) already pins placeholder filling, the env.set cache creation (row `CreatesTheGoCachesTheEnvNames`) and the older-policy refusal. D4's new tier-1 test and D13's "row of the D4 test" duplicate it at a higher tier.

### [MEDIUM] Resolved PATH misses session pane lines

**Location:** `_lym/discussion/decision-record.md:91`

**Issue:** `LineWithEnv` appends `outerPathTail` (`:"$PATH"`) at `internal/tenting/paneline.go:62`, expanded by the pane shell, not by lym.

### [MEDIUM] D10's refusal goes through refusedStart, not missinglayer.go

**Location:** `_lym/discussion/decision-record.md:128`

**Issue:** `refusedStart` (`internal/shuttleengine/tenter.go:262-263`) gives the approval way forward for every tenter refusal. `MissingLayer` is called only from `HostGitStartRefusal` (`internal/tenting/hostgit.go:158`) and matches a different line.

### [MEDIUM] Dropping npm_config_cache changes untented sessions

**Location:** `_lym/discussion/decision-record.md:80`

**Issue:** `internal/langtable/languages.yaml:257-264` keeps the session setting so sessions get a cache of their own. D5's Rationale says untented sessions stay as they are. Three lenses reached this.

### [MEDIUM] Pre-Prepare cache creation loses its source

**Location:** `_lym/discussion/decision-record.md:61`

**Issue:** `createGoCachesAhead` (`internal/shuttleengine/tenter.go:652-668`) calls `tenting.CreateGoCaches`, which reads env.set, before `engine.Prepare`. The record re-sources only `forAgent`'s creation.

### [MEDIUM] Planting bound omits tool config files

**Location:** `_lym/discussion/decision-record.md:65`

**Issue:** `DOTNET_CLI_HOME` and `CARGO_HOME` beneath the agent cache make NuGet's user config and cargo's `config.toml` per-hub writable files that steer later starts.

### [MEDIUM] Budgets unchecked against a cold restore

**Location:** `_lym/discussion/decision-record.md:118`

**Issue:** `session_bytes: 16384` at `internal/tenting/agentpolicy/grants.yaml:450`. Request lines and headers count, per tenter `docs/network.md` Budgets. D9's rationale argues frequency, not size.

### [MEDIUM] Multi-machine rollout of the re-approved policy

**Location:** `_lym/discussion/decision-record.md:152`

**Issue:** `_tenter/grants.yaml` is tracked in Bolt; each machine approves and deploys separately.

### [MEDIUM] Deferred NuGet and rustup facts

**Location:** `_lym/discussion/decision-record.md:183`

**Issue:** The rubric counts documentation as a pin, but the record names no page, and one of the three questions is answered by reading a file on Neve. NuGet's home following `DOTNET_CLI_HOME` (shown by `NuGet.Common.dll`) also changes which `NuGet.Config` a tented restore reads, which the record does not state.

### [MEDIUM] Tenter-side work and the split are the parent's call

**Location:** `_lym/discussion/decision-record.md:181`

**Issue:** The record asks for tenter fixture and code changes and a release the run cannot make, and leaves the target version unnamed.

### [MEDIUM] NuGet decisions of the trial note

**Location:** `_lym/discussion/decision-record.md:182`

**Issue:** The note's Decided section and D5 disagree on the http-cache's place and the role of `~/.nuget/packages`.

### [LOW] Farm first-run variables are ambiguous

**Location:** `_lym/discussion/decision-record.md:77`

**Issue:** `internal/langtable/languages.yaml:118-129` holds `{home}` and `{temp}` entries that clash with D5.

### [LOW] Which tent settings D4 creates

**Location:** `_lym/discussion/decision-record.md:61`

**Issue:** The wording covers non-directory values and host paths, and the link check covers only the cache root.

### [LOW] D10's bound omits ways past required

**Location:** `_lym/discussion/decision-record.md:130`

**Issue:** tenter's own way forward drops `required`, and the nested-start heuristic can pass it outside tenter.

### [LOW] npm's builtin config is not probed

**Location:** `_lym/discussion/decision-record.md:94`

**Issue:** The probe names only `etc/npmrc`.

### [LOW] Scope In names tenter's fixture

**Location:** `_lym/discussion/decision-record.md:12`

**Issue:** Scope In and D1 disagree on whose repository changes.

### [LOW] fnm link fact unpinned

**Location:** `_lym/discussion/decision-record.md:92`

**Issue:** The claim is true on Neve, but the record gives no observed result, so each round repeats the check.

### [LOW] No check that the policy sets required

**Location:** `_lym/discussion/decision-record.md:199`

**Issue:** The criterion checks only the refusal message.

### [LOW] D2's write claim and D12's TMPDIR wording

**Location:** `_lym/discussion/decision-record.md:38`

**Issue:** `startTempDir` and `emptyAccountDir` (`internal/tenting/tenting.go:493-526`) write under lym's temp root inside a nested start.

### [LOW] Q13 missing from Open risks

**Location:** `_lym/discussion/decision-record.md:186`

**Issue:** Half of an open parent question lives only in the support log.

## Rejected

- No fork finding was rejected outright. Duplicates were merged: the Codex roots finding came from interactions, walkthrough and bound-breaker; npm_config_cache from existing-paths, interactions and walkthrough; the D10 refusal path from existing-paths, walkthrough and bound-breaker. The farm-variables finding came from interactions (MEDIUM) and walkthrough (LOW) and is kept at LOW: D5 settles the values it names, and only the unnamed extras are open. Bound-breaker's nested-heuristic point is folded into F15.
