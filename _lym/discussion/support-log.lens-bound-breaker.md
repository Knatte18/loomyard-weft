```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked each claim, bound and guarantee in the decision record.

**Findings**

1. **MEDIUM, D5.** Moving `GOPROXY` into the Go row's session settings breaks the `file://~/` URL.
   - Evidence: `expandHome` in `internal/hubgeom/hubgeom.go` expands only a value that opens with `~/` (`strings.CutPrefix(value, "~/")`).
   - Today `env.set` expands `file://~/`. Moved as written, `GOPROXY=file://~/go/pkg/mod/cache/download,...` reaches go with a literal `~`.
   - Fix: the decision names how lym expands it, either a `{home}`-style token or prefix expansion for `file://~/`.

2. **MEDIUM, D5 and D2.** The claim "The settings reach a session's start and a nested code run's start alike" breaks at tenter's `env.keep`.
   - Evidence: the shipped `env.keep` is an exact list: PATH, HOME, …, `GOPATH`, `GOFLAGS`, `GOTOOLCHAIN`, `TMPDIR`, `LC_*`, `LYM_*`. It holds none of `GOCACHE`, `GOMODCACHE`, `GOPROXY`, `NUGET_PACKAGES`, `NUGET_FALLBACK_PACKAGES`, `NUGET_HTTP_CACHE_PATH`, `DOTNET_CLI_HOME`, `UV_CACHE_DIR`, `npm_config_*` or `CARGO_HOME`.
   - Counterexample: a session pane env carries `UV_CACHE_DIR` from the row, tenter drops it, and uv writes to `~/.cache/uv` in the private home. The nested start has no writable home, so the write fails there, which breaks D2's claim that "no tool needs a writable home".
   - Fix: the record names the `env.keep` additions. These are a tenter fixture change, so D1's list must name them too.

3. **MEDIUM, D6.** "Rewrites each `PATH` entry that is a link" misses fnm's actual entry.
   - Evidence on Neve: the `PATH` entries are `/run/user/1000/fnm_multishells/<id>/bin`. `bin` is no link. Its parent `<id>` is a link to `~/.local/share/fnm/aliases/default`, which links on into `node-versions/...`.
   - A per-entry link test leaves the entry unchanged, and tenter grants nothing under `/run`, so `node` is still not found.
   - Also, the `aliases` directory is outside D6's `exec` grant on `node-versions`.
   - Fix: resolve every component of each entry, as `filepath.EvalSymlinks` does, and say so.

4. **MEDIUM, D1.** The record contradicts itself on the bump.
   - "lym's move to that release stays with the task `tenter-bump-v0-12-0` … this design adds no second bump" conflicts with "one tenter release carrying all of them costs one more bump".
   - Tenter's `release-v0-13-0` depends only on `nested-start-private-tmp-dir`. So D4–D11's fixture changes (`except`, `required`, `size`, removed git grants, `${agent_cache}`, new `env.keep` entries) land in a later tenter release and need a second lym bump, or they must be added to v0.13.0, which tenter's board does not show.
   - Fix: state which one, and name it in Open risks.

5. **MEDIUM, D4 and D10.** The record does not cover the upgrade path for hubs whose approved `_tenter/grants.yaml` holds the old policy.
   - tenter refuses a changed file with 125, and no lym program writes `_tenter/`. Each tented hub (`lyt` today, `cs` and `sbone` after R1) keeps the old approved copy until the operator copies and re-approves the new one.
   - Counterexample: a new lym passes `--set agent_cache=…` against an old copy that declares no such placeholder. Or it sets `GOCACHE` beneath `${agent_cache}` while the old copy grants only `~/.cache/lym-agent/go-build`. Either way the build fails or the start is refused.
   - Fix: name the operator's re-approval as a step, with its ordering against the deploy. A record that names none hands downstream a halt.

6. **MEDIUM, D9.** The measurement crosses run limits and may not reach the path it measures.
   - Run limits: the Python and TypeScript sandbox hubs hold no `_tenter/grants.yaml`. A tented run there needs the operator to copy and approve the policy, interactively, plus a `shuttle.tenting` write. Scope rules out "turning `shuttle.tenting` on in any hub", and the record names no operator step.
   - Measured path: Go and NuGet restore first from the host's read-only cache, so "an empty agent cache" sends almost nothing on Neve and understates a machine whose host cache lacks the modules.
   - The rubric also asks for evidence that the run reached the download, such as tenter's log line per host. None is named.

7. **MEDIUM, D10.** The bound contradicts the decision.
   - The bound says "a hub on a machine without a layer runs untented, as with tenting off, until the operator acts". Under `required: true` the start is refused, so the session does not launch and the run halts. It does not run untented.
   - `required` also covers every layer, not just `namespaces`. The policy header today describes a start without the landlock layer, which would now be refused.
   - Fix: state that the bound is refusal.

8. **LOW, D6.** A real `etc/npmrc` beneath any Node install refuses every hub's starts.
   - The probe runs from the machine-wide policy, so it refuses a Go hub's starts too.
   - None exists on Neve today: no `node-versions/*/installation/etc` was found.
   - Fix: bound the probe to hubs whose row grants the Node toolchain, or state the machine-wide effect.

9. **LOW, D4.** The record omits the Codex engine.
   - Its template lists `~/.cache/lym-agent/go-build` and `go-mod` as `writable_roots`, per the lookup. A Codex session would keep the machine-wide caches D4 removes, which crosses `PATTERN-engine-parity`.
   - Codex is parked, so this is LOW.

10. **LOW, D11 and the memory Constraint.** "Only D11 bounds a session's places" holds only per start, not per machine.
    - With about ten concurrent sessions at 8 GiB plus 1 GiB each, the places can still exceed RAM.
    - An outer session's `/tmp` also holds every nested gate call's directory and test binaries. That `lym`'s own tiers fit in 8 GiB is unmeasured, and only the Auto-mode assumptions say so.

**Claims attacked**

- D1, no second bump: broken (4).
- D2, no writable home is needed in a nested start: broken (2).
- D2, nested writes go to the `TMPDIR` tenter names: held.
- D3, a missing default path gets no rule and tents still work: held for Go. A comma-list `GOPROXY` falls through on not-found.
- D4, only a hub's own sessions reach its cache: held. Link refusal on the root: held. A link inside the cache resolves under Landlock.
- D4, old approved copies: broken (5).
- D5, `GOPROXY` expansion: broken (1).
- D5, settings reach code runs: held for pane and gate env, since `gatecli` `run.go` and `tierrun.go` use the session env. Broken at `env.keep` (2).
- D6, the `PATH` link rewrite: broken (3).
- D6, the npmrc probe: held on Neve, with the reach noted in 8.
- D7, `except` behaviour: held. `/etc` is no place parent.
- D8, no global git config: held. The tent's git rewrite is not set through the files those grants named.
- D9, cold restore "once per hub": held for warm caches. The measurement method is broken (6).
- D10, the bound: broken (7).
- D11, the size bound: held per start, not per machine (10).
- D12: held.

**Tool calls**

- Grepped for consumers of `Session.Settings` and for tilde expansion: my context lacked how session settings reach starts and how they are expanded.
- Listed fnm's multishell links, the fnm entries on `PATH` and any Node `etc/npmrc`: my context lacked the real shape of the fnm `PATH` entry.
- Grepped `internal/tenting` and `internal/shuttleengine` for `insteadOf` and `GIT_CONFIG_*`: my context lacked how the tent's git rewrite is set, to check D8.
- Read `expandHome` and the session-env functions in `internal/hubgeom/hubgeom.go`: my context lacked the expansion rule, to check D5's `GOPROXY` move.
- Read the shipped policy's `env` section and grepped for session-env users: my context lacked `env.keep` and whether gate code runs take session settings.
