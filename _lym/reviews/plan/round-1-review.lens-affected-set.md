```yaml
lens: affected-set
outcome: reported
```

The affected-set lens covers what each card's change forces outside the card. The full set I found for each change, and the cards that cover it:

**Per-change list**

- **`ForAgent`, `AgentConfinement` and `tentConfinement` re-signed (card 2).**
  - Set: `AgentConfinement` (`internal/shuttleengine/tenter.go:116`), `tentConfinement` (`tentaccount.go:238`), `operatorLaunchInTenter` (`internal/claudecli/machine.go:377`), `brokerHub.confined` (`internal/creelcli/smoke_broker_sandbox_test.go:110`), and the three `tentConfinement` callers.
  - Covered by card 2.
- **`CreateGoCaches` deleted (card 2).**
  - Set: `Runner.createGoCachesAhead` (`tenter.go:661`), whose callers are `prepareLaunch`, `open.go:207` and `relaunch.go:66`.
  - Covered by card 2.
- **Shipped policy text replaced (card 2).**
  - Set: TestAgentPolicy_MatchesTenterLymAgentTestData; the TestAgentPolicyLag spans (rm-guard, `local_tcp`, `ports: [443]`, all still in the v0.16.0 fixture); `brokerHub.fittedAgentPolicy` (lym_temp span, read_only, private tmp line); `sandboxhub` TestAgentPolicyEnvNamesFollowTheShippedPolicy (env.keep is the same in both copies); `autorunfiles` read_only entries; `confineTaskStart`.
  - Covered by card 2.
  - `tenternetdoc` reads only `docs/tenter-network.md`, so card 2's claim that it reads the shipped policy is wrong but harmless.
- **D13 refusal of a found policy without `agent_cache` (cards 2 and 3).**
  - Set: every staged grants file a tented start resolves under.
    - shuttleengine: the inline hub policy, `git_check`, `boltDeclaringRecords`, `boltWithNoHostGitPolicy`, and TestTentAccount's `declares` and `grants: {}`.
    - tenting: the TestForAgent rows and TestForAgent_FillsTheGitShimDir.
    - claudecli: TestOperatorLaunchInTenter.
    - Not affected:
      - `accountrelaunch_test.go:560` runs at shim, so nothing resolves a policy.
      - `tenterreach_test.go:197` stages no grants file.
      - The gatecli and hardencli tented tests use hubforge hubs, which have no `_tenter`.
  - Covered by cards 2 and 3.
- **Agent cache written under the home (cards 2 and 4).**
  - Set: shuttleengine runner and seams tests (`quietTentSockets` fills the home); TestCheckStart (sets HOME and the seam); TestOperatorLaunchInTenter (sets HOME); creelcli smoke tests (HOME set at `smoke_broker_test.go:156`); tenting hub tests (`confineTaskStart` sets HOME).
  - Covered by cards 2, 4 and 6. No test writes the real home.
- **`TentNames` drop in `LineWithEnv` (card 4).**
  - Set: callers `gaterun/child_unix.go:40`, `cardverify/runner.go:108`, `languageconfig/renamecheck.go:70`, `driftengine/steprun.go:145` and `sourceformat/tool.go:50`. Their tests use stub `Confinement`s with no `TentNames`, so they are unchanged.
  - Covered by card 4.
- **Tented sessions take the tent-block values.**
  - Set: `docs/languages.md` (card 1); `docs/overview.md` (card 4); `docs/typescript-hub.md:83-95` (no card).
  - Partly covered by cards 1 and 4. Finding F2.
- **Launch PATH becomes literal and link-resolved (card 5).**
  - Set:
    - Tests:
      - `tentVars` call sites in TestRunner_StartsSessionsInTenter, its Open subtest and TestTentAccount.
      - `codeRunVars`.
      - The `quietTentSockets` PATH default.
      - `tenter_test.go:502` and `:948`.
    - `Unwrap` reads the new word with no change.
    - Docs: `docs/overview.md` (card 5) and `internal/shuttleengine/doc.go:208` (no card).
  - Partly covered by card 5. Finding F1.
- **`refusedStart` way forward for layer refusals (card 3).**
  - Set: tests ARefusedStartStartsNoSession and TestCodeRunConfinement ARefusedStartRunsNothing (the unchanged branch); the accountrelaunch notice "tenter approve" (unchanged branch); `docs/overview.md` (card 3); `internal/shuttleengine/doc.go:73-74` (no card).
  - Partly covered by card 3. Finding F1.
- **New `agent_cache` placeholder and its creation (card 2).**
  - Set: `internal/shuttleengine/doc.go:55-69`, which lists every placeholder lym fills and every directory created before a start; tenting package doc; `grantssections.go`; `export_test.go`; `docs/overview.md`.
  - Card 2 edits `doc.go`, but only for "sentences on the Go caches", and `doc.go` holds none. Finding F1.
- **Codex template loses two roots (card 7).**
  - Set: `template.yaml`; TestLoadConfig_Template and its doc comment (`prepare_test.go:965`, `:977`); `docs/overview.md:1011`; `codexengine/doc.go`.
  - Covered by card 7.
- **npmrc read probe (card 6).**
  - Set: no test pins the read-probe list; the only read-probe user is `tentcredentials_test.go:36`, which runs the real probe.
  - Covered by card 6.
- **Row gains `Tent` (card 1).**
  - Set: TestShipped_SessionSettingsOfEachRow. No reflective test of `langtable.Row` was found.
  - Covered by card 1.

**Findings**

- **F1.** MEDIUM, consistency, `internal/shuttleengine/doc.go` (cards 2, 3 and 5).
  - Three cards change behaviour the package doc states. Card 3 and card 5 list `doc.go` only under **Uses**. Card 2 edits it only for Go-cache sentences it does not hold. So three passages go stale:
    - `doc.go:73-74` says every tenter refusal, including "approved on a layer missing now", has `lym tenter approve` as its way forward. Card 3 changes that way forward to the layer and `shuttle.tenting`, and adds the operator-halting D13 and link refusals.
    - `doc.go:208` says a session gets the shim "ahead of its pane's own PATH". Card 5 makes a launch's PATH lym's own, link-resolved.
    - `doc.go:55-69` lists every placeholder lym fills and every directory it creates, with no `agent_cache` and no agent cache.
  - Evidence: `internal/shuttleengine/doc.go:55-75` and `:208-211`. A grep of `doc.go` for "Go cache", "GOCACHE" and "lym-agent" finds nothing.
  - Fix: put `internal/shuttleengine/doc.go` under **Edit** on cards 3 and 5 with these sentences named, and retarget card 2's `doc.go` bullet to the placeholder list and the cache creation.
- **F2.** LOW, consistency, `docs/typescript-hub.md` (cards 1 and 4).
  - The doc says every agent session exports `npm_config_cache=~/.npm/agent-sessions` and that an `env.vars` value moves it. Under D5 the tent block's per-hub `npm_config_cache` replaces both in a tented start, because card 4's `TentNames` drop also drops a hub `env.vars` entry of that name. No card targets this doc. Card 1 updates `docs/languages.md` and card 4 updates `docs/overview.md`.
  - Evidence: `docs/typescript-hub.md:83-95`.
  - Fix: add `docs/typescript-hub.md` to card 1 or card 4, with a sentence that a tented session uses the hub's agent cache.
- **F3.** NIT, consistency, card 2 Intent.
  - Card 2 says `internal/tenternetdoc/tenternetdoc_test.go` reads the shipped policy's sections. It reads only `docs/tenter-network.md`'s yaml block. It also says v0.16.0 leaves the network section as it is, but the shipped `session_bytes` changes. Every listed test still passes; only the stated reason is wrong.
  - Evidence: `internal/tenternetdoc/tenternetdoc_test.go:27,45`; the v0.16.0 fixture, line 488.

Tool calls:
1. Grepped `internal/shuttleengine/doc.go`, `paneline.go` and `codexengine/doc.go` for PATH, cache and refusal wording, because the manifest had not read the package docs.
2. Read the tenter paragraphs of `internal/shuttleengine/doc.go` (lines 55-80, 108-125, 200-215), to confirm the stale sentences.
3. Searched for reflective struct tests, `Confinement` literals outside the core packages, the hub's codex config and the language docs, because none of these were in the manifest.
4. Grepped the per-language hub docs for tented cache wording, to find docs outside the cards' targets.
5. Read `docs/typescript-hub.md:80-96` and `docs/languages.md:105-116`, to confirm what the TypeScript paragraph claims.
6. Grepped shuttleengine tests for read-probe list assertions, to settle what card 6's change affects.

I created no throwaway repository.
