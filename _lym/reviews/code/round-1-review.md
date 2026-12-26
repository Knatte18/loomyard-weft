---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/scope.go#ownPackageTiers
    summary: "Under the batch key, a hub whose tier0 is of another language runs no test of the packages that depend on the cards, since every hub-language tier above tier0 is narrowed to the cards' own packages"
    fix: "Let the lowest declared tier of the hub's language take the role tier0 has today. In internal/gatecore/guards.go give OwnPackageTiers a parameter dependentsTier int, and skip a tier when tier.Number == dependentsTier or its Covers holds dependentsTier, in place of the two literal zeros. In ownPackageTiers in internal/gatecli/scope.go pass the first of hubTiersAmong(cfg, cfg.TierNumbers()), or 0 when that is empty. A hub of one language always declares tier0 (planTierRuns refuses it otherwise), so its result does not change. Update both docstrings, which name tier0, and add rows to TestOwnPackageTiers in internal/gatecore/guards_test.go for dependentsTier 1 with kept tiers 1 and 2, where only a tier that does not cover tier 1 is narrowed."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/redfirstcheckout.go#ensurePackages
    summary: "Red-first skips a tier's own build as soon as any other directory holds packages, so a tier whose directory lacks them runs without them and the check can end as unjudged, an exit a red-first gate passes"
    fix: "Keep today's rule when no directory holds packages: every distinct build runs. When some directory does, also run the own build (gate.tiers.<tier>.build) of each tier whose packages are held neither at the worktree root nor in that tier's dir, each distinct build once. A tier that declares no own build keeps today's check, so a hub of one language with one gate.build changes nothing. ensurePackages gets only dirs and builds today, so pass it the chosen tier numbers and select the builds inside it through c.cfg.Tier and c.cfg.BuildOf. Update its docstring, and add a row to the table in internal/gatecli/redfirsttypescript_integration_test.go with two tiers in two dirs, each with its own build and only the first dir holding node_modules. That the integration rig can declare two tier dirs is unverified."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/scopekind_test.go#checkOtherLanguagesBeside
    summary: "The every-row test the goal asks for never calls a row's own scope derivation: computeScope gets only the other languages' tiers, and tier0's narrowed share is a literal, so a new row whose derivation handed shares to another language's tier would still pass"
    fix: "Extend checkOtherLanguagesBeside, which TestKindRegistries_CoverEveryDeclaredKind runs for every row. With request.tiers holding tier0 and all the others, call scopeKindOf(cfg).derive with a scopeCall of form scopeBase, a base and a root, and assert that the returned scope's tiers map holds no number of others. Then call computeScope with the same request and assert that forTier(number).whole is true for each of others. A root that is no git repository gives a whole share per kept tier for the kinds that derive per directory, so the first assertion can fail there. For the Go kind a whole fold returns no tiers map, so use a repository with a commit if that row is to narrow. Unverified: that every kind returns whole and no error for a root outside a repository, and whether a tier0 test may start git; when it may not, put the calls in a tier1 test that loops over langtable.Shipped().Names(). Also unverified: that the assertion fails when a derivation reads keptTiers in place of hubKeptTiers."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/config.go#CheckDirs
    summary: "Two builds with one command, one with no dir and one that writes the anchor dir out, pass the check that env and timeout_min agree, and then become one build once the default dir is filled in, so one of the two declarations is silently ignored"
    fix: "decodeConfig does not know the anchor, but CheckDirs, which a config write runs, does. After its dir checks, take filepath.Rel(worktreeRoot, anchorDir) and return checkBuildsAgree(cfg.WithDefaultDir(relative).declaredBuilds()), wrapped with useRefusal like the errors beside it. Keep the check in checkTiersTogether for what a load can tell. Add a row to TestCheckDirs in internal/gateslot/config_test.go with gate.build without a dir and a tier build that names the anchor dir with another timeout_min. A hand-edited gate.yaml that no config write checks stays uncaught; say so in the docstring of checkBuildsAgree only if it is left that way."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tiers.go#planTierRuns
    summary: "The go vet run over the importers always takes tier0's env, parallel and timeout_min, also when tier0 is of another language than the hub's"
    fix: "Take those three from the tier hubModuleTier(cfg) returns, and keep the run's number 0 and its -tags tier0, so a hub of one language gets the same run. vetStepRun looks its tier up by number, so pass it the tier beside the number and let the tagTiers caller pass cfg.Tier(number). Extend the tiers_test.go row that plans importers with a hub whose tier0 is of another language and whose tier1 sets an env."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/redfirstcheckout.go#ensurePackages
    summary: "When a tier's own build passes but makes no packages, the refusal names gate.tiers.<tier>.build as the build that ran and then tells the reader to change gate.build, which that tier does not use"
    fix: "Make checkoutLanguage.buildWayForward a func(key string) string in internal/gatecli/redfirstcheckout.go, and have redfirstpython.go and redfirsttypescript.go build their text from that key in place of keyName(buildKey). ensurePackages passes keyName(buildKey) in the refusal for no declared build, and the joined key names of the builds that ran in the last refusal."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/dotnet-hub.md:100
    summary: "The build section still says gate.build is the one build a call runs for every shared_build tier, and that a failed build fails every opted-in tier, which a tier's own build now makes untrue"
    fix: "Say that gate.build is the build step of every tier with shared_build that declares no gate.tiers.<tier>.build of its own, and that a call runs each distinct step once. Change the sentence that opens \"A failed or timed-out build fails every opted-in tier\" to say it fails every opted-in tier with that step."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:1124
    summary: "The farm guide says a call's later farm runs skip the hub's build, but each distinct build now has a farm key of its own, so a run with another build builds again; the farmBuildStep comment has the same stale wording"
    fix: "In docs/gate-farm.md say that the call's first such run with a build step runs that step first, and that later runs with the same step skip it. In internal/gatecli/farmattempt.go:264 change \"is the hub's build as a farm run runs it\" to say it is the build step of the run's tier. In docs/python-hub.md (the red-first paragraph that opens \"When neither the worktree root\") and the matching paragraph of docs/typescript-hub.md, say that each distinct build step of the key's tiers runs, gate.build by default."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1815
    summary: "The overview says a repository with no code of the hub's language gives a tier nothing to run, but a tier of another language now runs whole there"
    fix: "Write that a repository that holds no code of the hub's language yet gives a tier of that language nothing to run, so the tier passes and says so."
---

# Review of round 1, segment code

The diff builds what the board entry asks for.
A tier may name its own `scoper` and `build`, the hub's languages are derived, and `covers` is held to one language.
A tier of another language runs whole on every path I traced, and its line for writers names its language.
No finding blocks.
The three MEDIUM findings are two places where a hub of several languages tests less than it should, and one gap in the proof the operator asked for.

**What was run:** tier0 over `gateslot`, `gatecli`, `unusedimports`, `loomcli`, `verifytree` and `langtable` passed, with 3453 passed, 0 failed and 72 skipped.
Tier1 over the same packages without `langtable` passed, with 3881 passed, 0 failed and 6 skipped.
`go vet` passed on `gateslot`, `gatecli`, `unusedimports` and `loomcli`.
F1 to F6 come from reading the code; I did not reproduce them in a hub of several languages.

## Focus entries

1. **Another language's tier runs whole:** holds for that tier in the computed, `--base`, `--card`, all, `--tier0-base`, `diff_only`, own and batch paths.
   An inert-only diff and `watch_paths` can still leave it nothing to run, as the config asks, and explicit targets reach it as typed.
   What goes wrong is the hub's own language when tier0 is of another one (F1, F5).
2. **Readers of the hub's row:** the readers that concern one tier now read that tier's row or build, bar the vet run (F5).
   The rest belong to the study's later tasks, or are named under Rejected.
3. **Any combination of languages:** the choosing code names no language, and compares row names and table kinds.
4. **The every-row test:** it covers config load, checks, derived languages, tier lines, `covers`, builds and planning with no edit for a new row.
   It does not run a row's scope derivation (F3).
5. **One build per command and directory:** the call, the farm key, the green fingerprint and the blocked and closing lines agree on it.
   The exceptions are a default dir against a written one (F4) and a skipped build in red-first (F2).
6. **Red-first and unused imports:** tier and build choice is right, and a key with no tier of the hub's language is unjudged with a reason.
   F2 and F6 are the gaps.
7. **Config and writer-facing text:** the template, package docs, command help and `pattern/PATTERN-language-table.md` agree with the code.
   Three guides do not (F7, F8, F9).

### [MEDIUM] The batch key drops the dependent packages when tier0 is of another language

**Location:** `internal/gatecli/scope.go#ownPackageTiers`
**Issue:** `gatecore.OwnPackageTiers` narrows every tier above tier0 that does not cover it, on the premise that tier0 runs the packages that depend on the cards.
With `gate.scoper: go`, a Python tier0 and a Go tier1, the hub's kept tiers are `[1]`, so tier1 runs the cards' packages alone.
The Python tier0 runs its own tests, so no run holds the dependents.
The card key's line that says the batch key "runs the packages that depend on them" is then false.
A run over the whole tree at landing still covers them.

### [MEDIUM] Red-first skips a needed build when another directory holds packages

**Location:** `internal/gatecli/redfirstcheckout.go#ensurePackages`
**Issue:** `ensurePackages` returns at once when `holdsPackages` finds packages in any one of the directories.
Take two TypeScript tiers in `a` and `b`, each with its own build, and a worktree where only `a/node_modules` exists.
The build of `b` never runs, and `linkPackages` links nothing for `b`.
The run of `b` then fails before it records a test case, which reads as "ran none of them", and the check ends as unjudged.
A red-first gate passes that exit, so a fix tested only in `b` goes unproven.

### [MEDIUM] The every-row test does not run any row's scope derivation

**Location:** `internal/gatecli/scopekind_test.go#checkOtherLanguagesBeside`
**Issue:** the goal asks for a proof "with a test that goes over every row of the table, so a new row is covered with no edit".
The test calls `computeScope` with the other languages' tiers only, so `deriveTierShares` never calls the row's `derive`.
The narrowed share of tier0 is written by hand and given to `withOtherLanguageTiers`.
A derivation that read all kept tiers, and not only those of the hub's language, would pass.

### [LOW] Equal builds can disagree once the default dir is filled in

**Location:** `internal/gateslot/config.go#CheckDirs`
**Issue:** `checkBuildsAgree` runs while the config loads, before `WithDefaultDir`.
A `gate.build` with no dir and a tier's build with `dir: .` and another `timeout_min` have different IDs there, so the config is accepted.
In a hub anchored at the root both then get the same ID, and the call heeds only the first tier's env and timeout.

### [LOW] The importers' vet run takes another language's env

**Location:** `internal/gatecli/tiers.go#planTierRuns`
**Issue:** `vetStepRun(cfg, 0, …)` copies tier0's env, parallel and timeout.
The diff moved the scope's module directory to `hubModuleTier`, but this reader still takes tier0.
With a Python tier0, `go vet` runs without the `GOFLAGS` or `CGO_ENABLED` the Go tiers set.

### [LOW] The way forward names a build key the tier does not use

**Location:** `internal/gatecli/redfirstcheckout.go#ensurePackages`
**Issue:** the last refusal lists the keys of the builds that ran, such as `gate.tiers.tier0.build`.
It then prints `buildWayForward`, which always says to change `gate.build`.
A tier with its own build ignores that key.

### [LOW] The .NET guide still describes one build per call

**Location:** `docs/dotnet-hub.md:100`
**Issue:** the section says "`gate.build` is the one build a call runs for every tier with `shared_build`", and that a failed build fails every opted-in tier.
A tier may now hold its own build, and a failed build blocks only the tiers that share it.

### [LOW] The farm guide still describes one build per call

**Location:** `docs/gate-farm.md:1124`
**Issue:** the guide says the call's first run "runs the hub's build first" and later runs skip the build.
`farmBuildKey` gives each distinct build a key of its own, so a run with another build does not skip it.
The comment on `farmBuildStep` and the red-first paragraphs of the Python and TypeScript guides also name one build.

### [NIT] The overview's no-code sentence covers too many tiers

**Location:** `docs/overview.md:1815`
**Issue:** `withoutHubExtras` clears the no-code mark for a tier of another language, which then runs whole.
The sentence still says every tier has nothing to run.

## Rejected

- `internal/failuretrace/trace.go:345` and `internal/weaverengine/verify.go:400` read the module path from the hub's row, so a Go failure in a hub under another scoper is not traced to its card. The diff does not cause this, it costs a hint and no verdict, and tasks 2 and 4 do not name these readers.
- A Go guard test in an untagged file does not run when tier0 is of another language. The call prints a line that names the tests and the way forward, and the study leaves the Go extras for every language to task 6.
- `farmBar` and `farmLanguage` read the hub's row for a tier of another language. The study leaves the farm per tier language to task 8.
- Red-first judges only tiers of the hub's language. The study leaves the check per language to task 7, and the command's help says so.
- Equal builds with one absolute and one relative dir run twice. The goal tells builds apart by the directory written, and a second run costs only time.
