```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked each bound, guard and existing-code claim in the record.

**Claims attacked**

- D1, the bump task's move to v0.13.0: held. `tenter-bump-v0-12-0/_lym/discussion/decision-record.md:23` has the parent's added entry, "The bump waits for tenter to give a nested start a writable temp dir".
- D1, that `agentpolicy_test.go` fails while the two copies differ: held (`TestAgentPolicy_MatchesTenterLymAgentTestData`).
- D2, that tenter v0.13.0 sets the nested start's `TMPDIR`: held against tenter's `design-nested-start-private-tmp-dir.md` Goal, which says "whatever `env` keeps or sets".
- D2, that the agent cache is a grant both the outer and the nested start reach: held, as long as lym creates it before the start (tenter `grants-file.md`: "A grant whose path does not exist gets no bind").
- D3, that tenter gives a missing path no grant: held (`grants-file.md:46`).
- D4 bound, that a session can plant only a build-cache entry or a package: broken (F2).
- D4 bound, that no hub's session reaches another hub's cache, for tenter starts: held. A link planted under `&lt;hub&gt;/` resolves to a path no grant covers, so Landlock refuses it and the private home leaves it absent. The worst a session does is break its own hub's later builds.
- D4 bound for the Codex engine: broken (F3).
- D4 refusal of a cache value that is a link: held for the cache directory itself. It checks only that directory, not the row subdirectories under it, which a session can replace with links. The Landlock argument above contains the effect.
- D5, that a host-path setting is set only when its path exists, including in a nested start: held. The nested lym sees the outer start's bind.
- D6, that resolving links turns fnm's `/run` entry into the Node install's `bin`: held. On Neve, `readlink -f /run/user/1000/fnm_multishells/3908242_1797616402419/bin` gives `~/.local/share/fnm/node-versions/v22.24.0/installation/bin`, by way of the link `~/.local/share/fnm/aliases/default`.
- D6 bound, that the npmrc probe keeps a registry token out of the toolchain read: broken (F5).
- D6 bound, that a toolchain installed elsewhere is not reached: held (`~/.dotnet/tools` is on `PATH` and stays unreached).
- D7 bound, entries added between starts and during a start: held (`grants-file.md:75`). `/etc` children that are links behave as they do today.
- D8, that git finds no global config in the private home: held.
- D9, that only sent bytes count against a budget: held (tenter `docs/network.md:275`, "Bytes received are logged ... and never budgeted"). D9's conclusion that the budgets can stay is broken (F1).
- D9, that the prime's dobby sends budget events to the orch: held (PATTERN-tent-exits, Slack and mail).
- D10 bound, a nested start: held as written. A start taken as nested without an outer tenter is broken (F6).
- D10 claim that lym's refusal names the layer and the way forward: broken against the existing code (F4).
- D11 bound, that the sizes cap one start: held. A nested start's directory sits inside the outer start's `/tmp`.
- D13 bound, that a hub not yet re-approved is refused: broken for a hub run from more than one machine (F7).
- Constraints on `env.set` expansion, `env.keep`, `except` and `required`: held against tenter v0.12.0's `grants-file.md`, `nested-starts.md` and `running.md`.

**Findings**

**F1. MEDIUM · design · decision-record.md D9 (Decision and Rationale)**
D4 does not make D9's unchanged budgets fit a cold per-hub restore.
- The shipped `session_bytes` is 16384 bytes sent per start, across untrusted hosts (`internal/tenting/agentpolicy/grants.yaml:450`).
- `bytes_out` counts every byte the program sends, TLS included (`network.md:284-285, 342`).
- The package registries are not trusted routes; only `anthropic`, `github` and `github-api` are (PATTERN-tent-exits).
- Counterexample: the first start of a TypeScript, Python or Rust hub has no host cache (D5). Its `npm ci` or `uv sync` of a few hundred packages sends one request per tarball, each a few hundred bytes of headers and TLS records, and passes 16 KiB. The download is refused and the run halts for the operator.
- The same happens on a machine where Go's or NuGet's host cache has moved (D3).
- D9 rests on a figure no one has measured: the measurement is deferred to a follow-up note. The rubric files this as a deferred research question.

**F2. MEDIUM · design · decision-record.md D4 Bound and D5 (C#, Rust)**
The bound "a build-cache entry or a package" understates what a session can plant.
- `CARGO_HOME` and `DOTNET_CLI_HOME` are tool homes, not caches.
- NuGet reads its user home from `DOTNET_CLI_HOME`: the SDK's `/usr/lib/dotnet/sdk/10.0.116/NuGet.Common.dll` carries the string `DOTNET_CLI_HOME`. So `&lt;agent cache&gt;/.nuget/NuGet/NuGet.Config` becomes the user config that every later restore of the hub reads.
- Cargo reads `$CARGO_HOME/config.toml` (cargo's documented config search).
- Counterexample: a session writes `[build] rustc-wrapper = "&lt;agent cache&gt;/x"`, or adds a NuGet `packageSource` or `fallbackPackageFolders` entry. Every later tented start and host-started code run of the hub then runs the planted program or takes the planted feed.
- The bound must name config files that steer later starts.

**F3. MEDIUM · design · decision-record.md D4 (Codex `writable_roots`)**
The Codex config cannot name a per-hub directory.
- `configuredWritableRoots` (`internal/shuttleengine/codexengine/config.go:196-202`) expands only a leading `~/` in a static list from the shipped `template.yaml:7`. It has no hub value and no placeholder.
- So "the same per-hub directory" can only be written as a literal per hub, or as the parent `~/.cache/lym-agent/`. The parent breaks D4's bound that no hub's session reaches another hub's cache.
- A literal in the template also names the path outside `internal/lymdirs`, against the record's own Constraint and PATTERN-lym-files.
- The record names no mechanism.

**F4. MEDIUM · design · decision-record.md D10, and its Acceptance criterion and Notes line**
lym's existing refusal of a tenter-refused start gives the wrong way forward.
- tenter refuses with "the grants file sets required: true, and a layer is missing: %s; way forward: restore the layer, or drop required: true and approve again" (tenter v0.12.0 `cli/command.go:571`).
- lym wraps every refused check start in `refusedStart` (`internal/shuttleengine/tenter.go:262-263`). It marks the refusal for operator approval and says "review and approve it with tenter approve". Approving does not cure a missing layer.
- `MissingLayer` (`internal/tenting/missinglayer.go`), which the Notes point at, is called only by `HostGitStartRefusal` (`internal/tenting/hostgit.go:158`), not on the agent start path. It matches a different line ("was enforced when config ... was approved").
- The criterion's "existing refusal test over tenter's output" points at no test of this path. The candidate is the table in `TestRunner_StartsSessionsInTenter`, tier 0 (`internal/shuttleengine/tenter_test.go:60`, row `ARefusedStartStartsNoSession`).

**F5. LOW · design · decision-record.md D6 (npmrc probe and Bound)**
The probe covers only `etc/npmrc`, the global file.
- npm also reads its builtin config at `&lt;npm package root&gt;/npmrc`, for example `.../installation/lib/node_modules/npm/npmrc`, per npm's documented config files.
- That file lies under the `exec` grant on `node-versions` and is not probed. A token there stays readable.

**F6. LOW · design · decision-record.md D10 Bound**
`required: true` does not guarantee the outer layers when tenter takes a start as nested without being inside a tenter start.
- tenter's `nested-starts.md`, section "What the two conditions do not prove": an unprivileged user namespace plus a seccomp filter that kills the probe makes tenter count `namespaces` and `proc` as provided and pass `required: true`.
- Counterexample: a rootless-container style sandbox around the caller. Its namespaces, mounts and proxy are then whatever that sandbox provides.
- The bound says only that "a nested start counts `namespaces` and `proc` as the outer start's".

**F7. MEDIUM · design · decision-record.md D13 (Decision and Bound)**
The rollout breaks for a hub that more than one machine runs.
- `_tenter/grants.yaml` is tracked in the Bolt checkout (`git -C /home/knatte/Code/loomyard-LYMHUB/_bolt ls-files` lists `_tenter/grants.yaml`), so a copy made on one machine reaches every machine of the hub.
- Approval is per machine. Each lym deploy is per machine (PATTERN-lym-release).
- Counterexample: the operator copies and approves on Neve after Neve's deploy. A peer machine still on the old lym then meets a policy that declares `${agent_cache}`, which its lym never fills. tenter refuses a declared placeholder with no value.
- Even on a peer that runs the new lym, starts are refused until someone approves there.
- D13 should order the copy after every machine of the hub runs the new lym, and name an approval on each machine.

Tool calls:
1. tenter v0.12.0 `docs/network.md`, grepped for what the budgets count. Needed to attack D9's sent-bytes claim; it was not in the manifest.
2. `git ls-files` and a listing of the lym Bolt checkout, plus the `lymdirs` constant. Needed to tell whether `_tenter/` syncs across machines, for D13.
3. lym board files grepped for v0.13.0 and the bump decision. Needed to check D1's claim about the bump task.
4. The header of `design-tenter-bump-v0-12-0.md`, grepped for a decision. Same check for D1.
5. The bump run's `decision-record.md`, grepped for the added entry. Confirmed D1's claim.

I created no throwaway repository.
