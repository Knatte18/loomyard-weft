```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal or branch a card adds, I traced whether a real entry point reaches it and whether the guarded site recurs unguarded.

**Per guard, reachable or not**
- **Card 1, `parseTent` refusals** (no `NAME=value`, a name given twice, an unknown `{...}` placeholder, `{agent_cache}` not at the start, a `..` component): reachable, through a parse of the language table. Only an edit to the embedded table or a test's own table reaches them.
- **Card 2, D13 refusal of a policy that declares no `agent_cache`**: reachable. Any hub whose approved `_tenter/grants.yaml` predates the card hits it on a launch (`checkTenterStart`), a code run (`codeRunConfinement`) or a revival (`reviveLine`). The operator's launch (`operatorLaunchInTenter`) and nested starts hit it too.
- **Card 2, a missing grants file is not refused**: reachable, as an outside-a-hub or unconfigured hub. tenter then refuses the start itself.
- **Card 2, `ensureBeneath` refusing a link at the per-hub directory**: reachable, but only by a host process (the card says so). No grant writes the root.
- **Card 2/4, `ensureBeneath` refusing a component that is a link or no directory beneath the per-hub directory** (such as `{agent_cache}/go-build`): reachable. A session can replace that directory, since the `agent-cache` grant writes the per-hub directory.
- **Card 2/4, `ensureBeneath` refusing a `dir` not beneath the root**: not reachable. Card 2 always passes `AgentCacheRoot(home)/&lt;Hash8&gt;`. Card 4 passes only `{agent_cache}` values, and `parseTent` (card 1) already refuses a placeholder not at the value's start and any `..` component. The tent block comes from the embedded table alone.
- **Card 2, `CreateAgentCache` skipping on a failed check**: reachable, through `createGoCachesAhead` from `prepareLaunch`, `Open` (open.go:207) and relaunch (relaunch.go:66). The failure is logged, and the start's resolution refuses after.
- **Card 3, `markOperatorStep` at the three resolution sites**: reachable for both refusals above. Every path to `forAgent` during a run goes through those three sites: gatecli, hubgeom and hardencli code runs reach it through `CodeRunConfinement`, and reed revivals through `RevivalWrap`. No guarded site recurs unmarked within a run. `operatorLaunchInTenter` is not a run, `CreateAgentCache` only logs, and card 7's `readyHome` runs no check.
- **Card 3, `refusedStart` branch for the required-layer line**: the branch is reached, but its purpose (naming the missing layer) is not reachable for any real tenter line. See finding 1.
  - The line is reached when the approval recorded the layer as already missing, so `approval.Check` passes and the `required` check refuses (v0.16.0 `cli/command.go:563` then `:571-574`).
  - In the prime, `checkStart` returns the prime refusal before `refusedStart` (tenter.go:208), which is fine.
- **Card 3, `refusedStart` branch for a layer missing since the approval (`MissingLayer`)**: reachable on a machine that lost a layer after approval. `approval.Check` runs ahead of `required` (`command.go:563`; check.go:61 wording matches missinglayer.go:8).
- **Card 4, `tentSettings` on an absent gate config (no settings)**: reachable, as a hub with no `gate.yaml` (hubforge hubs, for example).
- **Card 4, `tentSettings` failing the start on any other load error**: reachable, as a broken or newer-build `gate.yaml`.
- **Card 4, a `~/` value set only when `os.Stat` finds it**: reachable (the dotnet row's `NUGET_FALLBACK_PACKAGES`).
- **Card 4, `LineWithEnv` dropping a caller entry a tent setting names**: reachable. Gate tiers and builds pass `confinedEnv` through gaterun; cardverify passes `HolderVars`; the rename check passes `hubgeom.EnvEntries`.
  - The same override recurs in `Confinement.Argv` (tenting.go:619, 632), where an `env` entry replaces `c.Env`'s. Today no `Argv` caller passes a tent-set name: claudecli passes `CLAUDE_CONFIG_DIR` and account variables, hardencli and hostgit pass nil.
  - `tentConfinement` copies `reader.TentEnv()` and `account.Env` over `Env` after `forAgent`. Claude's `TentEnv` is only the nonessential-traffic variable, so there is no live collision.
- **Card 5, `OuterPath` empty falling back to `"$PATH"`**: reachable for every revival (`revivalPath`). It is also reached, silently, for a launch whose resolved PATH drops every entry.
- **Card 5, `ResolvedPath` dropping an entry that resolves nowhere**: reachable.
- **Card 6, a home that cannot be found**: reachable only with no `HOME` and no passwd entry.
- **Card 6, `nodeConfigRefusal`**: reachable. `fnm-node` is an `exec` grant, and `exec` includes read (tenter v0.16.0 `docs/grants-file.md:55`). It is reached on a host start and in a nested code run's check, where the private home holds the `node-versions` bind.
  - The guarded state recurs unchecked in `operatorLaunchInTenter`, which starts a tented session with no check start (machine.go:339-399). See finding 3.
- **Card 6, credentials refusing first**: reachable.
- **Card 7, the agent cache root appended when `confined` and `dirs.Board` are set**: reachable on a first launch, a resume and a relaunch, through Prepare, and on an `Open` through `OpenLaunch`. `createGoCachesAhead` runs before each.
- **Card 7, the root left out while the cache is absent**: reachable only when the policy declares no `agent_cache` (refused later) or the creation failed (logged).
- **Card 7, refusing a launch whose home cannot be found**: reachable only with no `HOME`.

**Findings**

1. BLOCKING, consistency. Card 3, `internal/tenting#RequiredLayerMissing` / `requiredLayerLine` (`plan/03-operator-refusals.md`, Create and the `refusedStart` bullets).
   - Summary: `([^;]*)` stops at the first `;` inside the first layer's reason. `LayerNames` then sees an unclosed `(` and answers no name, so the required-layer way forward names no layer on any real tenter output.
   - Evidence: tenter v0.16.0 `cli/command.go:573-574` writes `listLayers(missing)`, each entry `name (reason)` (`command.go:676-681`). Every reason is the failed check plus a consequence that opens with `; ` (`internal/approval/report.go:36-58`, 107). `LayerNames` only names a layer at depth 0 (tenting.go:877-895). The card's test row uses a reason with no `;`, so it passes anyway.
   - Fix: match the list up to tenter's fixed tail `; way forward: restore the layer, or drop required: true and approve again`. Give the test row a real reason that holds `;`.

2. LOW, design. Cards 2 and 4, `internal/tenting#ensureBeneath`, its refusal of a `dir` not beneath the root (`plan/02-agent-cache-policy.md` bullet "It refuses a dir that is not beneath the root"; card 4 "refuses a link or a value outside the root").
   - Summary: no caller can pass such a `dir`. `AgentCacheDir` always lies beneath the root, and `parseTent` (card 1) already refuses `..` and a misplaced `{agent_cache}` in the only table the tent settings come from.
   - Evidence: `plan/01-langtable-tent-block.md` `parseTent` bullets; `plan/02-agent-cache-policy.md` `AgentCacheDir` bullet.
   - Fix: per the rubric's prescribed-refusal rule, write it as a fail-loud wiring guard with no reaching test, or drop it.

3. LOW, scope. Card 6, `internal/shuttleengine#checkStart`; the recurring site is `internal/claudecli#operatorLaunchInTenter`.
   - Summary: the operator's own tented launch runs under the same shipped policy and its `fnm-node` read, but makes no check start. A readable `npmrc` is never probed there.
   - Evidence: `internal/claudecli/machine.go:339-399` resolves `AgentConfinement` and calls `Argv` with no `checkStart`. The lym and gh credential probe is missing there too, so the gap predates this plan.
   - Fix: either name the operator's launch as outside D6's probe in card 6's Bound, or probe it too.

Tool calls:
- Read `TentEnv` in `internal/shuttleengine/claudeengine/tentaccount.go`: the context lacked the variables an engine copies over `Confinement.Env` in `tentConfinement`, which decides whether that copy can override a tent setting.

No throwaway repository was created.
