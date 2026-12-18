## Goal

Settle the tent grant design the study `docs/research/tent-grants-by-tool-query.md` proposes, closing each of its ten findings,
so every tented session and code run, whatever its hub's language, starts from one policy built of these parts:
a fixed read of the system directories, writes only where lym names them, read-only host package caches at their default paths,
and the toolchains installed in the home.

## Scope

In:

- The shipped agent policy `internal/tenting/agentpolicy/grants.yaml` and its twin in tenter's lym-agent fixture.
- The start lym builds in `internal/tenting`: placeholder values, the variables it sets, `PATH`, the check start.
- A tent block in each language row of `internal/langtable/languages.yaml`.
- The Codex engine's writable roots in `internal/shuttleengine/codexengine/template.yaml`.
- The bump to the tenter release that carries this design's policy.
- `docs/overview.md`, `docs/tenter-network.md`, the study's preamble and its index entry in `docs/research/README.md`.

Out:

- The bump to tenter's v0.13.0, and the removal of `${tmpdir}` that taking its fixture brings (D1, D2).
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

### D2 — A nested start writes only its own temporary directory and the hub's agent cache

Decision: A gate call from a tented session stays a nested start.
It writes its temporary files beneath the directory tenter v0.13.0 makes for it and names in `TMPDIR`, and its tool caches beneath the hub's agent cache of D4.
Every tool write that would land in the home goes to the agent cache through the row's tent settings of D5, which the nested start's lym sets again and the policy's `env.keep` passes on.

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
Before each start lym creates the cache and each subdirectory its row's tent settings name, in place of creating the directories `env.set` names today.
The check start refuses a start whose value is a link or does not lie beneath `~/.cache/lym-agent/`.
The Codex engine's `writable_roots` name the same per-hub directory in place of the two machine-wide ones, and the policy's header names what a session can plant there.

Bound: a session can plant a build-cache entry or a package that a later start of its own hub links; no hub's session reaches another hub's cache.

Rationale: it keeps builds warm across runs and shrinks the planting reach from the machine to one hub.

### D5 — Each language row's tent block names its cache variables; Go and NuGet also read the host's cache

Decision: Each language row gains a tent block (new) of settings that `internal/tenting` applies to every tented start it builds, a session's, a host-started code run's and a nested code run's alike, and to no untented process.
A setting may hold `{agent_cache}` (new), which lym fills with D4's directory, and a leading `~/`; a setting whose value is a host path is set only when that path exists at the start.
Both policy copies' `env.keep` list every tent setting's variable.

- Go: `GOCACHE` and `GOMODCACHE` beneath the agent cache, and `GOTOOLCHAIN=local`.
  `GOPROXY` stays in the policy's `env.set` as the `file://` URL of the host's `~/go/pkg/mod/cache/download` then `proxy.golang.org`, and `go-module-downloads` stays a `read` on that path.
- C#: `NUGET_PACKAGES`, `NUGET_HTTP_CACHE_PATH` and `DOTNET_CLI_HOME` beneath the agent cache, the farm row's first-run variables, and `NUGET_FALLBACK_PACKAGES` the host's `~/.nuget/packages` when it exists.
  The grant `nuget-packages` stays a `read` on that path.
- Python: `UV_CACHE_DIR` beneath the agent cache; no host cache is granted.
- TypeScript: `npm_config_cache` beneath the agent cache; the row's session setting `npm_config_cache=~/.npm/agent-sessions` goes.
- Rust: `CARGO_HOME` beneath the agent cache; no host cache is granted.

Bound: a host cache grant shows every project's packages in that cache to every tent, as `go-module-downloads` does today; the grants stay on the narrowest directories, `cache/download` beneath Go's and the package folder for NuGet.

Rationale: uv, npm and cargo have no mode that reads a read-only cache and writes elsewhere, so each writes its own per-hub cache; Go's file proxy and NuGet's fallback folders read a host cache and write elsewhere.
A tent block, not the session settings, keeps untented sessions as they are and reaches the code runs that never read the session settings.

### D6 — Toolchains in the home get `exec` at their default directories, and `PATH` is resolved

Decision: The policy grants `exec` on each home toolchain directory at its default path: `~/.local/share/uv/python`, `~/.local/share/fnm/node-versions`, `~/.rustup` and `~/.cargo/bin`.
Before a start, lym resolves every link along each `PATH` entry of the caller, keeps the resolved entry, and drops an entry that resolves nowhere.
fnm's entry `/run/user/<uid>/fnm_multishells/<id>/bin` thereby becomes the Node install's `bin` beneath `node-versions`.
The git shim directory is put first after the rewrite, as today.
The check start probes each granted Node install's global `etc/npmrc` for reading and refuses the start while one exists, naming the file.

Bound: a session reads and runs every toolchain installed at those paths, every Node and CPython version included, whatever its hub's language; a toolchain installed elsewhere is not reached; an `etc/npmrc` under any Node install refuses every hub's tented starts on that machine.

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

Rationale: D4 makes a cold restore happen once per hub, not once per start, and only sent bytes count against a budget.
A credentialed feed is a hand-written route per hub, and no hub on Neve is shown to use one.

### D10 — A start without every layer is refused

Decision: The shipped policy sets `required: true`, so tenter refuses a start on a machine missing any layer, `namespaces` included, whatever the approval shows.
lym's refusal of such a start names the missing layer and the way forward: turn `shuttle.tenting` off for the hub.

Bound: on a machine missing a layer every tented start of every hub is refused and its run halts until the operator turns tenting off or restores the layer; a nested start counts `namespaces` and `proc` as the outer start's.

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

Decision: After the deploy that carries this change, the operator copies the shipped policy into `_tenter/` of each hub with tenting on and approves it with `lym tenter approve` from a host shell.
Until then the check start refuses a start whose approved copy declares no `agent_cache` placeholder, naming the copy and the approval as the way forward.

Bound: tented starts of a hub not yet re-approved are refused, and its runs halt until the operator acts.

Rationale: no lym program writes `_tenter/`, an approval is the operator's alone, and an old copy would otherwise start with the cache grants this design removes.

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
- NuGet fails a restore whose fallback folder is missing: the SDK 10.0.116 on Neve carries the resource `FallbackFolderNotFound` in `NuGet.Packaging.dll`.
- A tmpfs page is charged to the memory cgroup of the task that first touches it (Linux `Documentation/admin-guide/cgroup-v2.rst`, Memory Ownership); lym caps gate tier runs through `internal/proc` and no session.

## Auto-mode assumptions

- D4 picks one cache per hub over one per worktree.
- D11's sizes are picked without a measurement of a session's temporary files.
- D6's Rust paths follow rustup's defaults; Neve has no Rust, so no Rust start is tried.

## Open risks

- tenter's task `nested-start-private-tmp-dir` is running; D1 and D2 rest on its landing as its board entry describes, and on the tenter hub taking D1's policy changes and D11's `size` into a release, which the orch asks of the tenter orch.
- The note `trial-step3-rerun-cs-sbone` records as decided that NuGet's http-cache lands in the private home and that tenter binds `~/.nuget/packages` as the global folder; D5 moves the http-cache to the agent cache and the host folder to a fallback folder. Question for the parent: does this design replace that note's NuGet decisions once it lands, with the trial run against v0.13.0 as the note says?
- NuGet's fallback folders are read from NuGet's documentation and were not tried in a tent.
- Whether a hub's restore leans on `~/.nuget/NuGet/NuGet.Config` for a private feed is not shown, since the study read no file's content.
- With `CARGO_HOME` moved, cargo finds subcommands installed in `~/.cargo/bin` only through `PATH`; rustup's reads of `CARGO_HOME` are untried.
- Follow-up for the parent to file as a note: measure a cold restore's sent bytes in each sandbox hub under `mode: log`, which needs the operator's approval of a measuring policy there.

## Acceptance criteria

- D1: lym's policy and tenter's fixture parse equal at the required tenter version: `internal/tenting/agentpolicy_test.go` holds it, unchanged in intent.
- D2: a nested code run inside a tented start writes its temporary files beneath the `TMPDIR` tenter names and its caches beneath the hub's agent cache: a tier-2 test in `internal/tenting` runs `go test` of a small module nested in a tented start and passes.
- D3: Review: the policy names no placeholder whose value a tool's answer fills, and no start runs a tool's cache query.
- D4: the start fills `${agent_cache}` with a directory beneath `~/.cache/lym-agent/` that differs between two hubs and creates it, and the check start refuses a value that is a link or lies outside it: one table-driven test in `internal/tenting`, tier 1.
- D5: a tented session's start and a host-started tented code run both carry the row's tent settings with `{agent_cache}` filled, an untented session's environment carries none of them, and a host-path setting is left out when the path is missing: rows of one test in `internal/tenting`, tier 1; every tent setting's variable is in the policy's `env.keep`: a tier-0 test over the language table and the policy.
- D6: a `PATH` entry with a link anywhere along it is replaced by its resolved path, one that resolves nowhere is dropped, and the git shim stays first; the check start refuses a start while a granted Node install holds a readable `etc/npmrc`: rows of the start test, tier 1.
- D7: Review: the `etc` grant's `except` list names the entries D7 lists, in both policy copies.
- D8: Review: neither policy copy holds a grant on `~/.gitconfig` or `~/.config/git`.
- D9: Review: `docs/tenter-network.md` says a refused download shows as a budget event sent to the orch, and that the operator raises the budget.
- D10: a start refused for a missing layer surfaces a message naming the layer and `shuttle.tenting`: a row of the existing refusal test over tenter's output.
- D11: Review: both policy copies set D11's sizes on the two places.
- D12: Review: the study's preamble reads `status: acted-on` and its index entry agrees, so `cmd/lym/researchpreamble_test.go` passes; `docs/overview.md` names the per-hub agent cache and tenter's `TMPDIR` in place of `~/.cache/lym-agent/go-build`, `go-mod` and lym's temp-root `TMPDIR`.
- D13: the check start refuses a start whose approved copy declares no `agent_cache` placeholder, naming the copy and `lym tenter approve`: a row of the D4 test.

## Notes for the plan writer

- `internal/tenting/missinglayer.go` reads tenter's missing-layer refusal; D10's `required` refusal has its own line beside it.
- `internal/tenting/tenting.go` creates the Go caches from `env.set` today; D4 replaces that source.
- The C# row's farm first-run variables sit in `internal/langtable/languages.yaml`.
