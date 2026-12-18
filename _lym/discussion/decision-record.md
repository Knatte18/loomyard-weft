## Goal

Settle the tent grant design the study `docs/research/tent-grants-by-tool-query.md` proposes, closing each of its ten findings,
so every tented session and code run, whatever its hub's language, starts from one policy built of these parts:
a fixed read of the system directories, writes only where lym names them, read-only host package caches at their default paths,
and the toolchains installed in the home.

## Scope

In:

- The shipped agent policy `internal/tenting/agentpolicy/grants.yaml`, taken from tenter's lym-agent fixture at the release D1 names.
- The start lym builds in `internal/tenting`: placeholder values, the variables it sets, `PATH`, the check start.
- A tent block in each language row of `internal/langtable/languages.yaml`.
- The Codex engine's writable roots: `internal/shuttleengine/codexengine/template.yaml` and the roots `readyHome` in `internal/shuttleengine/codexengine/codexengine.go` adds.
- The bump to the tenter release that carries this design's policy.
- `docs/overview.md`, `docs/tenter-network.md`, the study's preamble and its index entry in `docs/research/README.md`.

Out:

- The bump to tenter's v0.13.0, and the removal of `${tmpdir}` that taking its fixture brings (D1, D2).
- tenter's fixture and code changes of D1 and D11, which the tenter hub makes.
- tenter's templates under its `templates/`, which serve tenter run by hand.
- A walk of a tented session's opens to build an `/etc` needs list.
- Measuring a restore's sent bytes, and a trusted route for a credentialed feed (D9).
- Turning `shuttle.tenting` on in any hub, and approving a policy in a hub (D13).

## Decisions

### D1 — The policy changes ride a tenter release after v0.13.0, and this change bumps lym to it

Decision: The task `tenter-bump-v0-12-0` moves lym to tenter's v0.13.0, which holds the `private` section and the nested start's private temporary directory (tenter's task `nested-start-private-tmp-dir`); this design starts from that.
The policy changes of D4 to D8, D10 and D11 land first in tenter's `cli/testdata/lym-agent/grants.yaml`, with D11's `size` in tenter's code, in a tenter release after v0.13.0.
That covers the `${agent_cache}` placeholder and grant, the removed agent Go cache grants, `GOCACHE` and `GOMODCACHE` out of `env.set`, the `env.keep` entries of D5, the toolchain grants, the `except` list, the removed git grants, `required` and the sizes.
This design's change bumps lym's `go.mod` to that release and takes the fixture into lym's copy in the same change.

Rationale: `internal/tenting/agentpolicy_test.go` fails while lym's policy and tenter's fixture differ, so a lym-only edit cannot land.

### D2 — A nested start's tools write only its own temporary directory and the hub's agent cache

Decision: A gate call from a tented session stays a nested start.
Its tools write their temporary files beneath the directory tenter v0.13.0 makes for it and names in `TMPDIR`, and their caches beneath the hub's agent cache of D4.
Every tool write that would land in the home goes to the agent cache through the row's tent settings of D5, which the nested start's lym sets again and the policy's `env.keep` passes on.
lym's own writes of a nested start, its session directory and the `${account_dir}` stand-in, stay under lym's temp root through the `lym-temp` grant, among lym's own write grants D4 keeps:
`startTempDir` takes the caller's `TMPDIR` only when it lies directly under that root, and tenter's nested `TMPDIR` lies under `/tmp`.

Bound: a write a tool makes in the home that no tent setting redirects fails in a nested start; the way forward is to add that tool's variable to its row's tent block.

Rationale: the parent chose tenter's nested directory on `tenter-bump-v0-12-0`; the agent cache is a real grant that both the outer and the nested start reach.

### D3 — Grant each tool's default path; ask no tool

Decision: The policy names every host cache and toolchain by its literal default path, such as `~/go/pkg/mod/cache/download` and `~/.nuget/packages`.
lym runs no tool's cache or toolchain query before a start, and no placeholder carries a path a tool answered.
A machine that moved a cache gets no rule for the default path, since tenter gives a grant on a missing path none, and its tents work without that host cache (D5).

Rationale: on Neve every query answers the default, and the approved file then shows the operator every path a tent reads.

### D4 — One agent cache per hub replaces the machine-wide agent caches

Decision: The writes of a tented start are the worktree, the private `/tmp` and home, lym's own write grants as today, and one agent cache directory per hub.
The cache lies beneath `~/.cache/lym-agent/`, one subdirectory per hub, its path built by `internal/lymdirs` and filled into a new placeholder `${agent_cache}` (new), granted `read`, `write` and `exec`.
It replaces the grants `agent-go-build-cache` and `agent-go-module-cache`.
Before each start lym creates the cache and, beneath it, each value of its row's tent settings that opens with `{agent_cache}`, in place of creating the directories `env.set` names today;
it creates no other value a tent setting holds, such as `GOTOOLCHAIN=local` or a host path.
The creation `createGoCachesAhead` in `internal/shuttleengine/tenter.go` runs before an engine's Prepare takes the same new source, so the per-hub cache exists before Codex's writable roots are read.
The start's resolution refuses a start whose value is a link or does not lie beneath `~/.cache/lym-agent/`, where it refuses an older policy today.
The Codex engine's Prepare adds the per-hub agent cache that `internal/lymdirs` builds to the writable roots it hands Codex, beside the records checkout and git dirs it adds today,
only while the hub's tenting is on and once the folder exists, as it leaves out a configured root that does not exist;
`readyHome` in `internal/shuttleengine/codexengine/codexengine.go` assembles those roots.
`internal/shuttleengine/codexengine/template.yaml` drops `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod` from `writable_roots`.
The policy's header names what a session can plant in the cache.

Bound: a session can plant a build-cache entry, a package, or a tool config file under a tool home the tent block points into the cache:
NuGet's `NuGet.Config` under `DOTNET_CLI_HOME` and cargo's `config.toml` under `CARGO_HOME`, the tool homes D5's C# and Rust settings place there.
Such a file can add a package feed or name a program, such as cargo's `build.rustc-wrapper`, that later tented starts and host-started tented code runs of the same hub follow.
Only a start that carries its hub's tent settings looks in the cache; no other hub's start reaches it.
A Codex session writes only its own hub's cache.
A subdirectory a session replaced with a link that resolves nowhere fails that hub's later starts until the operator removes it from a host shell;
one that resolves to a directory takes the tool's writes there, where the tent's grants still bound them.

Rationale: it keeps builds warm across runs and shrinks the planting reach from the machine to one hub.

### D5 — Each language row's tent block names its cache variables; Go and NuGet also read the host's cache

Decision: Each language row gains a tent block (new) of settings that `internal/tenting` applies to every tented start it builds, a session's, a host-started code run's and a nested code run's alike, and to no untented process.
A setting may hold `{agent_cache}` (new), which lym fills with D4's directory, and a leading `~/`; a setting whose value is a host path is set only when that path exists at the start.
Both policy copies' `env.keep` list every tent setting's variable.
Where a tent setting and a session setting name the same variable, the tent setting's value replaces the session setting's in a tented start, and an untented session keeps the session setting.

- Go: `GOCACHE` and `GOMODCACHE` beneath the agent cache, and `GOTOOLCHAIN=local`.
  `GOPROXY` stays in the policy's `env.set` as the `file://` URL of the host's `~/go/pkg/mod/cache/download` then `proxy.golang.org`, and `go-module-downloads` stays a `read` on that path.
- C#: `NUGET_PACKAGES`, `NUGET_HTTP_CACHE_PATH`, `NUGET_PLUGINS_CACHE_PATH` and `DOTNET_CLI_HOME` beneath the agent cache, and `NUGET_FALLBACK_PACKAGES` the host's `~/.nuget/packages` when it exists.
  From the C# farm settings in `internal/langtable/languages.yaml` the tent block takes the entries with literal values:
  `DOTNET_CLI_TELEMETRY_OPTOUT=1`, `DOTNET_NOLOGO=1`, `DOTNET_SKIP_FIRST_TIME_EXPERIENCE=1`, `DOTNET_GENERATE_ASPNET_CERTIFICATE=false`, `DOTNET_ADD_GLOBAL_TOOLS_TO_PATH=false`, `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true`, `DOTNET_MULTILEVEL_LOOKUP=0` and `MSBUILDDISABLENODEREUSE=1`.
  It takes none of the farm's `{home}` and `{temp}` entries.
  The grant `nuget-packages` stays a `read` on that path.
- Python: `UV_CACHE_DIR` beneath the agent cache; no host cache is granted.
- TypeScript: `npm_config_cache` beneath the agent cache; the row's session setting `npm_config_cache=~/.npm/agent-sessions` stays for untented sessions; the tent block's value wins in a tented start.
- Rust: `CARGO_HOME` beneath the agent cache; no host cache is granted.

Bound: a host cache grant shows every project's packages in that cache to every tent, as `go-module-downloads` does today; the grants stay on the narrowest directories, `cache/download` beneath Go's and the package folder for NuGet.

Rationale: uv, npm and cargo have no mode that reads a read-only cache and writes elsewhere, so each writes its own per-hub cache; Go's file proxy and NuGet's fallback folders read a host cache and write elsewhere.
A tent block, not the session settings, keeps untented sessions as they are and reaches the code runs that never read the session settings.

### D6 — Toolchains in the home get `exec` at their default directories, and `PATH` is resolved

Decision: The policy grants `exec` on each home toolchain directory at its default path: `~/.local/share/uv/python`, `~/.local/share/fnm/node-versions`, `~/.rustup` and `~/.cargo/bin`.
Before a start, lym resolves every link along each `PATH` entry of its own process, keeps the resolved entry, and drops an entry that resolves nowhere.
It builds the resolved `PATH` in both places a start's `PATH` comes from:
the code-run `PATH` it builds from its own environment (`codeRunPath` in `internal/shuttleengine/tentaccount.go`),
and the pane line `Confinement.LineWithEnv` writes, where lym writes the resolved value `sessionPath` in `internal/shuttleengine/tentaccount.go` computes in place of the `"$PATH"` the line appends today (`outerPathTail` in `internal/tenting/paneline.go`).
fnm's entry `/run/user/<uid>/fnm_multishells/<id>/bin` thereby becomes the Node install's `bin` beneath `node-versions`.
On Neve, `readlink -f /run/user/1000/fnm_multishells/<id>/bin` gives `~/.local/share/fnm/node-versions/v22.24.0/installation/bin`, through the links `fnm_multishells/<id>` → `~/.local/share/fnm/aliases/default` → the install.
The git shim directory is put first after the rewrite, as today.
The check start probes each granted Node install's global `etc/npmrc` and npm's builtin config file `lib/node_modules/npm/npmrc` for reading, and refuses the start while one exists, naming the file.
On Neve neither file exists under the fnm install.

Bound: a session reads and runs every toolchain installed at those paths, every Node and CPython version included, whatever its hub's language; a toolchain installed elsewhere is not reached.
A `PATH` entry the pane shell adds after lym builds the line is not seen.
An `etc/npmrc` or `lib/node_modules/npm/npmrc` under any Node install refuses every hub's tented starts on that machine.

Rationale: uv's CPython and fnm's Node are unreachable in a tent today, and `node` is on `PATH` only through a link under `/run`; resolving links needs no per-tool query, and the probe keeps a registry token out of the toolchain read.

### D7 — `/etc` stays one read, with an `except` list

Decision: The `etc` grant keeps `read` on `/etc` with `except` naming `environment`, `environment.d`, `profile.d`, `default`, `fstab`, `apt`, `systemd`, `openvpn`, `samba`, `NetworkManager`, `cups`, `ppp`, `chatscripts`, `machine-id` and `sudoers.d`.

Bound: an entry a package adds to `/etc` between starts is read by the next start until the list names it; one added during a start gets no rule in that start.

Rationale: the list removes the places an administrator may keep a secret and the machine's identity, at the cost of one list.

### D8 — Remove the `gitconfig` and `git-user-config` grants

Decision: The policy drops both grants. A tented git reads the system config and the variables lym sets, and finds no global config in the private home.

Bound: a session's git loses the user's global ignore file and aliases; its commits run on the host with the real config.

Rationale: both files can hold a token or a credential helper's store, and a session needs neither for reading and staging.

### D9 — The network budgets stay; no route for a credentialed feed

Decision: The shipped policy's budgets stay as they are.
A download a budget refuses shows as tenter's budget event, which the prime's dobby already sends to the orch, and the operator raises the budget from a host shell.
No language gets a trusted route for a credentialed feed; a hub whose restore needs a credential keeps `shuttle.tenting` off.

The design rests on this estimate, made without a tented run.
Every fetch sends at least its request's line and headers, a few hundred bytes, inside the tunnel, and every request line and header counts against `session_bytes` (tenter v0.12.0 network document, Budgets section).
On Neve the sandbox hubs' locks name 102 npm tarballs (`lym-typescript`'s `package-lock.json`), 7 uv packages (`lym-python`'s `uv.lock`) and 14 NuGet libraries (one test project's `project.assets.json` in `lym-csharp`).
At 300 bytes a request, a cold npm restore sends about 30 KB, past the shipped `session_bytes: 16384`;
a cold NuGet restore, at about two requests a package, comes near it.

Bound: a hub's first cold restore whose requests pass `session_bytes` is refused, and the restore fails until the operator raises the budget in the hub's approved copy and approves it again on each machine, as D13 describes; on the figures above that holds for every TypeScript hub.

Rationale: D4 makes a cold restore happen once per hub, not once per start, and only sent bytes count against a budget.
A credentialed feed is a hand-written route per hub, and no hub on Neve is shown to use one.

### D10 — A start without every layer is refused

Decision: The shipped policy sets `required: true`, so tenter refuses a start on a machine missing any layer, `namespaces` included, whatever the approval shows.
lym's refusal of such a start names the missing layer and the way forward: turn `shuttle.tenting` off for the hub.
`refusedStart` in `internal/shuttleengine/tenter.go` recognises tenter's line opening `tenter: the grants file sets required: true, and a layer is missing:` (tenter v0.12.0 `cli/command.go:571`),
and replaces the approval way forward with one naming the layer and `shuttle.tenting`.
It keeps the `RefusalOperatorApproval` mark, so the run halts for the operator as for any other tenter refusal.

Bound: on a machine missing a layer every tented start of every hub is refused and its run halts until the operator turns tenting off or restores the layer; a nested start counts `namespaces` and `proc` as the outer start's.
A copy approved without `required: true`, as tenter's own refusal offers, starts without the missing layer, and lym does not refuse it.
A start tenter takes as nested inside a non-tenter sandbox gets that sandbox's namespaces, not a refusal (tenter v0.12.0 nested-starts document, What the two conditions do not prove section).

Rationale: without `namespaces` there are no private places and every tool's home write fails, so the design has no meaning there.

### D11 — Each private place gets a size

Decision: tenter gains a `size` on each `private` place, and the shipped policy sets 8 GiB for `/tmp` and 1 GiB for the home.
A write past the size fails with no space left on that place.

Bound: the sizes cap one start; the places of many concurrent starts can still pass the machine's RAM together.

Rationale: tenter sets no size, so the two places of one start can hold all the machine's RAM; D4 and D5 move the caches to disk.

### D12 — The study and the docs follow the change

Decision: The change sets the study's preamble to `status: acted-on` with an outcome naming this design, and updates its index entry in `docs/research/README.md` the same way.
It makes `docs/overview.md` say where a tent's temporary files and caches now lie, and `docs/tenter-network.md` say how a refused download reaches the operator.

Rationale: `PATTERN-research-preamble` requires the preamble update of a change that acts on a study, and both docs describe the start this design changes.

### D13 — The operator approves the new policy in each tented hub after the deploy

Decision: Once every machine that runs a hub with tenting on has the deploy that carries this change, the operator copies the shipped policy into `_tenter/` of that hub.
The copy is tracked in the hub's Bolt checkout and so reaches every machine; the operator then approves it with `lym tenter approve` from a host shell on each such machine.
Until then the start's resolution refuses a start whose approved copy declares no `agent_cache` placeholder, naming the copy;
its way forward is the copy and the approval on each machine, once every machine that runs the hub has the deploy.

Bound: tented starts of a hub not yet re-approved are refused, and its runs halt until the operator acts.
Until a machine is approved, that machine's tented starts of the hub are refused.

Rationale: no lym program writes `_tenter/`, an approval is the operator's alone, and an old copy would otherwise start with the cache grants this design removes.

### Added after Discussion (arbiter, 2026-12-18): One landing change, waiting on the tenter release after v0.13.0 (answers F11, Q13)

Decision: The design lands as one change, as D1 and Scope In already say: the lym change that takes the policy bumps go.mod to the first tenter release after v0.13.0 that carries D1's fixture changes (D4 to D8, D10) and D11's size key, and takes that fixture into lym's copy in the same change. No part of the design is split off into a separate landing. The tenter version is not named here because tenter has not cut it; the plan of the implementing change names it once it exists, and that change does not start before the release exists. Asking the tenter hub for the fixture changes, the size key and the release is the orch's step, not a run agent's, as Open risks says. The Open-risks question line on one task or several (Q13) is answered by this entry: the next fixer removes that question line and keeps the tenter-release risk line and the measurement follow-up line.

Rationale: D1 already ties the policy, the fixture and the bump into one change because internal/tenting/agentpolicy_test.go fails while lym's policy and tenter's fixture differ, and Scope In lists the bump with every other part. Splitting would add landing tasks the board entry does not ask for, and only the operator files a task. The narrower reading is the one change the record already describes.

### Added after Discussion (arbiter, 2026-12-18): D5 replaces the NuGet cache placement of note trial-step3-rerun-cs-sbone once it lands; the note's trial is unchanged (answers F12, Q12)

Decision: From the change that lands this design, D5 governs where a tented NuGet writes: NUGET_PACKAGES, NUGET_HTTP_CACHE_PATH, NUGET_PLUGINS_CACHE_PATH and DOTNET_CLI_HOME lie beneath the hub's agent cache, and the host's ~/.nuget/packages is a read-only fallback folder. This replaces only the note's point that NuGet's http-cache lands in the scratch home. The note's other NuGet points hold under D5 unchanged: ~/.nuget/packages stays a read grant, the host's ~/.nuget/NuGet/NuGet.Config is never granted and the tent reads its own NuGet.Config beneath DOTNET_CLI_HOME, and no write grant on the host cache and no NuGetAudit=false are added. This task does not change the note or its trial: the trial runs against v0.13.0 as the note says, and whether to time it against this design's release is the note's own matter, outside this task's scope. The Open-risks question line on note trial-step3-rerun-cs-sbone is answered by this entry: the next fixer removes that question line.

Rationale: The note's Decided section is not a recorded operator decision: its body does not state that it records one, and the support log shows no operator turn. The board entry asks this Discussion to settle the tent grant design including the read-only cache kind, and D5 is that settlement for NuGet; it keeps every safety point of the note and moves only the http-cache from the private home to the per-hub agent cache, which D4 makes. The record's scope names no change to another board entry, so the narrower reading leaves the note's trial as written.

## Constraints

- `PATTERN-tent-exits` holds unchanged: no new trusted route (D9); the check start's probes gain D6's npmrc probe.
- `PATTERN-language-table`: a language's cache variables live only in its row's tent block; the policy's `env.keep` lists their names because tenter passes only kept variables, and a test holds `env.keep` to the rows.
- `PATTERN-engine-parity`: a Codex session gets the per-hub cache a Claude session gets (D4).
- `PATTERN-lym-files`: the agent cache's path is named only in `internal/lymdirs`.
- `env.set` in tenter takes no placeholder and expands only a leading `~/` or `file://~/` (tenter v0.12.0 grants-file document, Placeholders section); `hubgeom`'s expansion of session settings expands only a leading `~/`.
- tenter passes the caller's variables only as `env.keep` lists them (tenter v0.12.0 grants-file document).
- tenter's `except` builds a rule per child at the start, and is refused at or beneath a private place (tenter v0.12.0 grants-file document, Leaving out children section).
- tenter's `required` is one top-level key covering every layer (tenter v0.12.0 grants-file document, Format section); a nested start counts `namespaces` and `proc` as provided (tenter v0.12.0 running document).
- `namespaces` was once found missing on Neve for a tented commit's start, cause not established (`docs/research/area-trial-sandboxes-round-3.md`).
- The SDK 10.0.116 on Neve has an error for a missing fallback folder: `NuGet.Packaging.dll` carries the resource `FallbackFolderNotFound`; D5 sets `NUGET_FALLBACK_PACKAGES` only when the folder exists.
- NuGet uses fallback folders in place: "Projects using PackageReference use packages directly from this folder or from configured fallback folders." (Microsoft Learn, `nuget/consume-packages/managing-the-global-packages-and-cache-folders`).
  `NUGET_FALLBACK_PACKAGES` is "Global fallback packages folders." (Microsoft Learn, `nuget/reference/cli-reference/cli-ref-environment-variables`).
  No page says NuGet never writes a fallback folder; the `read` grant on `~/.nuget/packages` fails any such write.
- On Neve, `~/.nuget/NuGet/NuGet.Config` lists only the source `nuget.org` and no `packageSourceCredentials`.
  NuGet takes its user home from `DOTNET_CLI_HOME` (the name is in `/usr/lib/dotnet/sdk/10.0.116/NuGet.Common.dll`), so a tented restore reads its user config beneath the agent cache, not `~/.nuget/NuGet`.
- rustup's book, Installation, Choosing where to install: "`RUSTUP_HOME` sets the root `rustup` folder, which is used for storing installed toolchains and configuration options." and "`CARGO_HOME` contains cache files used by cargo".
  Its environment-variables page lists `RUSTUP_HOME` and has no `CARGO_HOME` entry; neither page says what a proxy in `~/.cargo/bin` reads when `CARGO_HOME` points elsewhere.
- A tmpfs page is charged to the memory cgroup of the task that first touches it (Linux `Documentation/admin-guide/cgroup-v2.rst`, Memory Ownership); lym caps gate tier runs through `internal/proc` and no session.

## Auto-mode assumptions

- D4 picks one cache per hub over one per worktree.
- D11's sizes are picked without a measurement of a session's temporary files.
- D6's Rust paths follow rustup's defaults; Neve has no Rust, so no Rust start is tried.

## Open risks

- tenter's task `nested-start-private-tmp-dir` is running; D1 and D2 rest on its landing as its board entry describes, and on the tenter hub taking D1's policy changes and D11's `size` into a release, which the orch asks of the tenter orch.
- The note `trial-step3-rerun-cs-sbone` records as decided that NuGet's http-cache lands in the private home and that tenter binds `~/.nuget/packages` as the global folder; D5 moves the http-cache to the agent cache and the host folder to a fallback folder. Question for the parent: does this design replace that note's NuGet decisions once it lands, with the trial run against v0.13.0 as the note says?
- With `CARGO_HOME` moved, cargo finds subcommands installed in `~/.cargo/bin` only through `PATH`; rustup's documentation does not settle what its proxies read of `CARGO_HOME`, and Neve has no Rust to try it on.
- Follow-up for the parent to file as a note: measure a cold restore's sent bytes in each sandbox hub under `mode: log`, which needs the operator's approval of a measuring policy there.
- Question for the parent: does this design land as one task or several (ledger Q13)?

## Acceptance criteria

- D1: lym's policy and tenter's fixture parse equal at the required tenter version: `internal/tenting/agentpolicy_test.go` holds it, unchanged in intent.
- D2: a nested code run inside a tented start writes its temporary files beneath the `TMPDIR` tenter names and its caches beneath the hub's agent cache: a tier-1 test in `internal/tenting`, beside the tier-1 tenter-start tests in `agentpolicy_hub_linux_test.go`, runs `go test` of a small module nested in a tented start and passes; it is a new behaviour, so a new test is admitted.
- D3: Review: the policy names no placeholder whose value a tool's answer fills, and no start runs a tool's cache query.
- D4: the start fills `${agent_cache}` with a directory beneath `~/.cache/lym-agent/` that differs between two hubs and creates it, and the check start refuses a value that is a link or lies outside it: rows of `TestForAgent` in `internal/tenting/tenting_test.go`, tier 0.
  One row replaces `CreatesTheGoCachesTheEnvNames` and pins the `${agent_cache}` value, built from the row's hub, and its creation; one row pins the refusal of a link or outside value.
- D5: a tented session's start and a host-started tented code run both carry the row's tent settings with `{agent_cache}` filled, and a host-path setting is left out when the path is missing:
  rows of `TestForAgent` (session start) and of `TestCodeRunConfinement` in `internal/shuttleengine/tenter_test.go` (host-started code run), both tier 0.
  An untented session carries no tent setting's value, and a TypeScript one keeps its session setting `npm_config_cache=~/.npm/agent-sessions`:
  the row `SwitchOffStartsOutsideAnInstalledTenter` of `TestRunner_StartsSessionsInTenter`, tier 0, holds an untented session's line.
  Every tent setting's variable is in the policy's `env.keep`: a tier-0 test over the language table and the policy, which stays.
- D6: a `PATH` entry with a link anywhere along it is replaced by its resolved path, one that resolves nowhere is dropped, and the git shim stays first:
  rows of `TestCodeRunConfinement` (the code-run `PATH`), of `TestRunner_StartsSessionsInTenter` (a session's resolved `PATH`) and of `TestConfinement_Line` in `internal/tenting/tenting_test.go` (the resolved value written in place of `"$PATH"`), all tier 0.
  The check start refuses a start while a granted Node install holds a readable `etc/npmrc` or `lib/node_modules/npm/npmrc`: a row of `TestConfinement_CheckProbesReads` in `internal/tenting/probe_test.go`, tier 1.
- D7: Review: the `etc` grant's `except` list names the entries D7 lists, in both policy copies.
- D8: Review: neither policy copy holds a grant on `~/.gitconfig` or `~/.config/git`.
- D9: Review: `docs/tenter-network.md` says a refused download shows as a budget event sent to the orch, and that the operator raises the budget.
- D10: a start refused for a missing layer surfaces a message naming the layer and `shuttle.tenting`: a row beside `ARefusedStartStartsNoSession` in `TestRunner_StartsSessionsInTenter`, `internal/shuttleengine/tenter_test.go`, tier 0, asserting the layer and `shuttle.tenting` in the message.
  Review: both policy copies set `required: true`.
- D11: Review: both policy copies set D11's sizes on the two places.
- D12: Review: the study's preamble reads `status: acted-on` and its index entry agrees, so `cmd/lym/researchpreamble_test.go` passes; `docs/overview.md` names the per-hub agent cache in place of `~/.cache/lym-agent/go-build` and `go-mod`, and names tenter's `TMPDIR` for a nested start.
- D13: the check start refuses a start whose approved copy declares no `agent_cache` placeholder, naming the copy and `lym tenter approve`: a row of `TestForAgent` beside `AnAccountDirWithoutTheLoginFileFailsAsAnOlderPolicy`, tier 0.

## Notes for the plan writer

- `refusedStart` in `internal/shuttleengine/tenter.go` gives every tenter refusal of a start the approval way forward; D10's `required` refusal is recognised there.
- `createGoCaches` in `internal/tenting/grantssections.go` creates the Go caches from `env.set` today, for the start's resolution in `internal/tenting/tenting.go` and, through `CreateGoCaches`, for `createGoCachesAhead`; D4 replaces that source at both.
- The C# row's farm first-run variables sit in `internal/langtable/languages.yaml`.
