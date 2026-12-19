---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/03-operator-refusals.md:5
    summary: "requiredLayerLine's ([^;]*) stops at the first ';', which lies inside every real layer reason at tenter v0.16.0, so LayerNames sees an unclosed '(' and answers no name: the required-layer way forward D10 asks for names no layer on any real tenter output."
    fix: "In card 3, replace the requiredLayerLine Create glyph's regexp with one that takes the list up to tenter's own fixed tail, such as regexp.MustCompile(`tenter: the grants file sets required: true, and a layer is missing: (.*); way forward: restore the layer, or drop required: true and approve again`), and say in the RequiredLayerMissing bullet that the answer is that list, which LayerNames splits at its depth-0 commas. Change the check error of the row ARequiredLayerMissingStartsNoSession to a reason shaped as tenter writes it, with a ';' inside the parentheses, such as 'tenter: the grants file sets required: true, and a layer is missing: namespaces (user namespaces are restricted; the program runs without namespaces of its own; way forward: allow unprivileged user namespaces); way forward: restore the layer, or drop required: true and approve again', and keep its wantErrText namespaces and shuttle.tenting. Evidence: tenter v0.16.0 cli/command.go:573-574 and :676-681, internal/approval/report.go:36-58 and :107; lym internal/tenting/tenting.go:877-895."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/02-agent-cache-policy.md:166
    summary: "Card 2 says the tier1 hub tests run unchanged, but under the shipped required: true tenter refuses every start on a machine missing a layer such as landlock or terminal, so Check and CheckLine fail the test with t.Fatalf before skipUnenforced can skip it."
    fix: "In card 2, move internal/tenting_test#confineTaskStart from Uses to Edit, and replace the bullet that says the hub tests run unchanged with this: confineTaskStart, after its ForAgentUnder call, makes one confinement.CheckLine(worktree, 'true') and calls t.Skipf when the error matches tenting.ErrRefused and holds 'the grants file sets required: true, and a layer is missing' (tenter v0.16.0 cli/command.go:573). Each hub test then skips where tenter refuses a start for a missing layer, as skipUnenforced skips one that goes on without it. Unverified: whether the creelcli tier2 smoke tests, which start sessions under the same shipped policy, need the same skip; their layer handling was not read. The target move passed lym loom validate-plan --overlay together with F3's moves."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/03-operator-refusals.md:21
    summary: "Cards 2 to 6 change behaviour that internal/shuttleengine/doc.go, ForAgent's doc comment, docs/typescript-hub.md and two pattern/ backgrounds state, and no card edits those passages: each card lists only the doc lines of its own topic, not every text that states the behaviour it changes."
    fix: "Card 2: widen the internal/shuttleengine/doc.go bullet, since doc.go holds no Go-cache sentence; the placeholder list at doc.go:55-64 gains agent_cache, the hub's agent cache, and the created directories at doc.go:71 gain the agent cache. Also add pattern/PATTERN-sole-parsers.md to Edit, with a bullet naming CreateAgentCache beside ForAgent in its grants-file entry (lines 36-37). Card 3: move internal/shuttleengine/doc.go from Uses to Edit, with a bullet rewording doc.go:72-73 for the two layer refusals' ways forward and for the D13 and link refusals that halt the run for the operator. Card 4: add internal/tenting#ForAgent, internal/shuttleengine/doc.go and docs/typescript-hub.md to Edit, with one bullet each. ForAgent's doc at tenting.go:306 should say Env also holds the row's tent settings, and doc.go:206-207 should name them among the variables the program gets. docs/typescript-hub.md:83-95 should say a tented session's npm cache is the hub's agent cache, which an env.vars npm_config_cache does not move. Card 5: move doc.go from Uses to Edit, with a bullet rewording doc.go:208 and :211: a launch's and a code run's PATH is lym's own with every link resolved, and a revival keeps the pane's. Card 6: move doc.go from Uses to Edit and add pattern/PATTERN-tent-exits.md to Edit, with a bullet naming the npmrc read probe and its refusal beside doc.go:81-99's probe list and tent-exits line 34. All of these target moves passed lym loom validate-plan --overlay together, with no new blocking finding."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/04-tent-settings.md:87
    summary: "The new row SwitchOffInATypeScriptHubCarriesNoTentSetting covers what SwitchOffStartsOutsideAnInstalledTenter already covers, since a launch with the switch off never resolves a confinement. Its typescript gate config also goes into inHub's Bolt checkout, which the parallel switch-on rows share, so tentSettings feeds npm_config_cache into their pane lines."
    fix: "In card 4, cut the SwitchOffInATypeScriptHubCarriesNoTentSetting bullet. The decision record's D5 criterion names SwitchOffStartsOutsideAnInstalledTenter as the row that holds an untented session's line, and that row stays as it is. Unverified: that the existing row still fails once a launch with the switch off carries a tent setting; it pins the line launch-cmd unchanged through fixed('launch-cmd') in internal/shuttleengine/tenter_test.go."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/04-tent-settings.md:42
    summary: "Card 4 says tentSettings fails rather than warns 'as hubgeom.sessionEnv does', but sessionEnv warns on a gate config that fails to load and adds no setting."
    fix: "In card 4's tentSettings bullet, replace 'It fails rather than warns, as `hubgeom.sessionEnv` does, since' with 'It fails rather than warns, unlike `hubgeom.sessionEnv`, which warns and adds no setting, since'. The failing behaviour stays. Evidence: internal/hubgeom/hubgeom.go:158-177."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/01-langtable-tent-block.md:26
    summary: "internal/langtable/langtable.go holds 973 lines and internal/tenting/tenting.go holds 914, against PATTERN-file-length's cap of 1000. Cards 1, 2 and 4 add types and functions to both packages without naming the file each goes in."
    fix: "In card 1's Intent, add that Tent, tentFile, AgentCachePlaceholder and parseTent go in a new file internal/langtable/tent.go with a file header. In card 2's Intent, add that AgentCacheDir, CreateAgentCache, ensureBeneath and ErrNeedsOperator go in a new file internal/tenting/agentcache.go with a file header. In card 4's Intent, add that tentSettings goes there too. Neither file is a target, since the plan: handles name the packages."
  - id: F7
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/02-agent-cache-policy.md:102
    summary: "ensureBeneath's refusal of a dir that is not beneath the root cannot be reached: AgentCacheDir always lies beneath the root, and card 1's parseTent already refuses every tent value that could leave it."
    fix: "In card 2, write that branch as a fail-loud wiring guard: a panic naming the dir and the root, with no refusal text, no ErrNeedsOperator match and no reaching test. Keep the refusals of a link and of a component that is no directory as they are. In card 4's tentSettings bullet, drop 'or a value outside the root' from what the start's resolution refuses, and say that parseTent's refusals of .. and of a misplaced placeholder keep every {agent_cache} value beneath the cache."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/01-langtable-tent-block.md:64
    summary: "The rows ATentSettingWithNoName and ATentSettingNamedTwice are planned for refusals that never broke and guard nothing critical, which the test-economy rule does not admit."
    fix: "In card 1, drop the two rows ATentSettingWithNoName and ATentSettingNamedTwice from TestParse_RefusesAMalformedTable's new rows. Keep ATentSettingWithAnUnknownPlaceholder, ATentSettingWithTheCachePlaceholderInside and ATentSettingLeavingTheCache, which keep every {agent_cache} value beneath the hub's cache, and lower the card's estimate to match."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/02-agent-cache-policy.md:80
    summary: "Card 2 says tenternetdoc_test reads the shipped policy and that v0.16.0 leaves its network section as it is. That test reads only docs/tenter-network.md, and the shipped session_bytes changes."
    fix: "Reword the sentence in card 2: sandboxhub's judge_test reads the shipped env.keep, which v0.16.0 leaves as it is; autorunfiles' agentpolicy_test reads its read_only entries, also unchanged; and tenternetdoc_test reads docs/tenter-network.md alone. All three therefore stay valid unchanged."
---

### [BLOCKING] The required-layer matcher cuts the layer list inside its first reason

**Location:** `_lym/plan/03-operator-refusals.md:5`

**Issue:** Card 3's `requiredLayerLine` takes the layer list up to the first `;`, on the claim that the `;` opens tenter's own way forward.
At v0.16.0, `cli/command.go:573` writes `listLayers(missing)`, each entry `name (reason)` (`:676-681`).
Every reason is the failed check followed by a consequence that opens with `; ` (`internal/approval/report.go:36-58`, `:107`).
So the capture ends inside the first layer's parentheses.
`LayerNames` (`internal/tenting/tenting.go:877-895`) names a layer only at depth 0, so an unclosed `(` yields no name at all.
The planned row's reason holds no `;`, so it passes while every real refusal shows no layer name.
D10 asks for the missing layer to be named.

### [MEDIUM] The tier1 hub tests fail instead of skipping where a layer is missing

**Location:** `_lym/plan/02-agent-cache-policy.md:166`

**Issue:** The shipped policy gains `required: true` (fixture line 50).
tenter then refuses any start that lacks a layer (`cli/command.go:571-574`), where today a start goes on without `landlock` or `terminal`.
The hub tests call `Check` or `CheckLine` and `t.Fatalf` on its error before `skipUnenforced` runs (`agentpolicy_hub_linux_test.go:69-75`, `:99-104`).
So on such a machine they fail where today they skip.
Card 2 says they run unchanged.

### [MEDIUM] Docs that state the changed behaviour are on no card

**Location:** `_lym/plan/03-operator-refusals.md:21`

**Issue:** `internal/shuttleengine/doc.go` states four things the cards change:
- the placeholder list and the directories created before a start (`:55-71`, card 2);
- that every tenter refusal names `lym tenter approve` (`:72-73`, card 3);
- what the program inside tenter gets (`:206-207`, card 4);
- that a session's PATH is the pane's own after the shim (`:208`, `:211`, card 5).

It also lists the probes (`:81-99`, card 6).
Cards 3, 5 and 6 list `doc.go` under Uses alone.
Card 2 edits it for Go-cache sentences it does not hold.
`ForAgent`'s doc (`tenting.go:306`) says `Env` holds only the shell level, which card 4 makes false.
`docs/typescript-hub.md:83-95` describes the session npm cache that a tented start now replaces.
`PATTERN-sole-parsers` (lines 36-37) names only `ForAgent` as the reader of a grants file's placeholders.
`PATTERN-tent-exits` line 34 lists the probes without the npmrc probe that the decision record's constraint adds.
The method lists a card's own doc lines and misses the other texts that state the same behaviour.

### [MEDIUM] A redundant untented row that also contaminates the shared hub fixture

**Location:** `_lym/plan/04-tent-settings.md:87`

**Issue:** A launch with the switch off never reaches `forAgent`, so the new row can fail only where `SwitchOffStartsOutsideAnInstalledTenter` already fails.
D5's acceptance criterion names that existing row.
The row stages its gate config in `inHub`'s Bolt checkout, which the parallel switch-on rows share.
Card 2 makes that checkout's policy declare `agent_cache`, so `tentSettings` there would set `npm_config_cache` and change `hubLine`'s words, depending on which subtest runs first.

### [LOW] A false claim about hubgeom.sessionEnv

**Location:** `_lym/plan/04-tent-settings.md:42`

**Issue:** `hubgeom.sessionEnv` (`internal/hubgeom/hubgeom.go:158-177`) warns on a gate config that fails to load and adds no setting.
The card cites it as a precedent for failing.

### [LOW] New code lands near the file-length cap with no file named

**Location:** `_lym/plan/01-langtable-tent-block.md:26`

**Issue:** `langtable.go` is 27 lines under the cap, and card 1 adds a type, a file struct, a constant and a parse function to its package.
`tenting.go` is 86 lines under it, and cards 2 and 4 add five functions and their doc comments.
If they land in those files, the `PATTERN-file-length` test fails.

### [LOW] An unreachable refusal of a value outside the cache root

**Location:** `_lym/plan/02-agent-cache-policy.md:102`

**Issue:** `AgentCacheDir` builds the per-hub directory beneath the root.
Card 1's `parseTent` refuses `..` and a placeholder anywhere but at the value's start, in the only table tent values come from.
So no input reaches the refusal after those checks.
The rubric's prescribed-refusal rule says to drop such a branch or write it as a fail-loud guard.

### [LOW] Two parse rows the test-economy rule does not admit

**Location:** `_lym/plan/01-langtable-tent-block.md:64`

**Issue:** A malformed entry and a name given twice are ordinary parse refusals: neither broke before nor guards a write outside the cache.
The test-economy rule gives a case a row of its own only when it broke before or guards something critical.

### [NIT] A wrong reason for three policy readers staying valid

**Location:** `_lym/plan/02-agent-cache-policy.md:80`

**Issue:** `internal/tenternetdoc/tenternetdoc_test.go:27,45` parses `docs/tenter-network.md`'s block, never the shipped policy.
v0.16.0 changes the shipped `session_bytes` (fixture line 488).
The conclusion holds, since `env.keep` and `read_only` are unchanged, but the stated reason does not.

## Rejected

- guard-reach finding 3, the operator's own launch probing no npmrc: D6 puts the probe in the check start, `operatorLaunchInTenter` makes no check start (`internal/claudecli/machine.go:339-399`), and its missing credential probe predates this plan; the answer key asks for nothing there.
- repo-invariants finding 7, card 5 declaring no After: card 5's refs share their members with cards 2 and 4, so the rubric's card-order rule, which fires only where no ref of either card shows the reliance, does not fire, and the target moves above passed the gate's checks.
- The per-hub path built in `tenting.AgentCacheDir` instead of `internal/lymdirs`: `lymdirs` is a leaf of name constants importing `netdirs` alone (`internal/lymdirs/doc.go`), the hub-hashed `LymHostDirName` directories follow the same split, and the constraint's rule that only `lymdirs` names the path holds through `AgentCacheDirName`.
- The overview's tier0 estimate of about 1.3 seconds beside the cards' sum of 1.4: the figure says about, and both lie far inside the 60-second budget.
- Card 7's test setting `dirs.Board` to a hub with no `_lym`: `codexengine.LoadConfig` loads through `configengine.LoadOrTemplate` (`codexengine/config.go:103-104`), which falls back to the template base and still stacks the worktree layer, so only the roots differ as the card says.

## Focus verdicts

- Test reach (cards 2, 4): every test that stages a resolved policy is on cards 2 to 4, and no test writes the real home. `accountrelaunch_test.go:560` runs at shim, `tenterreach_test.go` stages no grants file, and the gatecli and hardencli hubs hold no `_tenter`. The tier1 hub tests break where a layer is missing (F2).
- Start resolution (cards 2, 4): the refusal, fill and creation order holds. `gateslot.LoadConfig(Dirs{Board})` stacks no machine or local layer, and neither sets `gate.scoper`, so it names the row `sessionEnv` names. `gateslot`'s dependencies hold no `internal/tenting`. The absent-config behaviour holds through `ErrConfigAbsent`. The cited precedent is false (F5).
- D4 against `ensureBeneath`: the link checks match D4, the root itself is left unchecked as D4's bound allows, setting directories are created through the same walk, and `createGoCachesAhead` logs and skips on a failed check. The outside-root refusal is unreachable (F7).
- Card 3 against D10 and D13: the approval-dropped line matches `missingLayerLine` at v0.16.0. The required line does not (F1). Every in-run path to `ErrNeedsOperator` passes the three marked sites.
- Card 5 against D6: a launch and a code run take the resolved PATH, a revival keeps `"$PATH"` through `revivalPath`, and every test pinning a line is on the card. `doc.go` goes stale (F3).
- Card 6: launches, revivals and code runs all probe the npmrc files through `checkStart`. The credentials-first split and the row's `tenter.home` seam work as planned.
- Card 7: the root is added on a first launch, a resume and an open when `confined` is set and the cache exists, and the planned test reaches it.
- Shipped policy and docs: the fixture account in card 2 matches v0.16.0, and D3, D7, D8, D9, D11, D12 and D4's planting bound are carried. Stale texts outside every card are in F3.
- Cross-card: the shared members and tests agree. The one contradiction is F4's shared Bolt checkout.
