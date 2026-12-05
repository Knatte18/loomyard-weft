---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/scope.go#listedPackages
    summary: listedPackages counts only the kept listed tiers, so a guard test of an edited tier inside the edited share runs twice, once in the edited tier's run and again by name in the guard step
    fix: "In internal/gatecli/scope.go, function listedPackages, loop over slices.Concat(keptTiers(cfg, request), sc.editedTiers) instead of keptTiers(cfg, request) alone, so each edited tier's share (sc.forTier(number).modules, already set by withEditedTiers before computeScope calls listedPackages at scope.go:323) adds its packages under its own number and every tier it covers. Update the doc comment of listedPackages and of the scope.listedPackages field to say the edited tiers' runs count too. In internal/gatecli/scopes_integration_test.go, step \"--card runs a dependent package's guard in the guard step unless a listed tier is or covers its tier\", drop []string{\"./consumer\", \"-run\", \"^(TestConsumerGuard)$\"} from the first wantArgs call's expected invocations, since the edited tier1 run over ./consumer already runs TestConsumerGuard. Unverified: that no other card-scope step expects a guard-step invocation inside an edited share; run the package's tier1 tests to confirm."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/gatecli/cardtiers.go#withEditedTiers
    summary: the board entry selects the packages whose test files the card edits, but the diff selects by each edited file's own tier, so editing a package's support test file or its tier0 test files never runs that package's tier1 tests
    fix: "In internal/gatecli/cardtiers.go, withEditedTiers, key the selection on the package: for each scope package in which the change edits any `_test.go` file (the existing inScope and suffix check), read the tiers of every `_test.go` file in that package's directory with testFileTiers, and add the package to edited[number] for each eligible number found. Keep a deleted or unparsable file adding nothing. Update the file header, the withEditedTiers doc comment and doc.go's `# Edited tiers` section to say a test-file edit in a package runs the package's tests of each such tier, and narrow the section's Bound line to a package where the change edits no test file. Add one TestWithEditedTiers row: a package holding a tier1 test file whose only changed file is a support `_test.go` with no test function and no tier tag, wanting tier1 over that package."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/tiers_test.go:341
    summary: the diff's change to TestGateTest_CardScope removed the only assertion that a vet run does not count as running its tier in the not-run line, and no other test holds it and no Loosened-Check trailer names it
    fix: "In internal/gatecli/tiers_test.go, TestPlanTierRuns, give the row \"a --card scope vets each tag tier no listed tier runs, after the listed tiers and before the guard group\" the field wantOtherTiers: []int{1, 3}, so the plan's tier1 and tier3 vet runs and its tier1 guard run still leave tier1 and tier3 among the other tiers. Unverified: that this row fails once notRunTiers counts a vet run; check by reading the run once with the vetStep condition removed."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-plan-spec.md:340
    summary: the plan spec's Per card paragraph says the card call runs only the tiers the key lists and does not test the tiers the key leaves out, and PATTERN-test-speed's tier table says tier1 runs only in the keys that list it; both are stale now that a card call runs the higher tiers whose test files the change edits
    fix: "In contracts/specs/loom-plan-spec.md, Per card bullet (lines 340-344), add after the sentence that the call runs every tier the key lists: \"It also runs each higher tier whose test files the change edits in one of those packages, over those packages.\" and narrow \"It does not test the rest of the module or the tiers the key leaves out\" to the tiers the key leaves out over the packages where the change edits none of their test files. In pattern/PATTERN-test-speed.md, tier table row tier1 (line 13), change the Costs cell to \"tens of seconds, runs in the keys that list it and at a card gate over the packages whose tier1 test files the card edits\"."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/cardtiers.go:132
    summary: the covered-package pass treats covers as transitive, so with tier2 covering 1, tier3 covering 2 and one package edited in all three, tier1's share loses the package to tier2, tier2's then loses it to tier3, and the package's tier1 tests never run
    fix: "In internal/gatecli/cardtiers.go, withEditedTiers, walk numbers from the highest down, and remove a package from edited[number] only when a higher number whose Covers holds number still holds that package after its own pass, the way dropCovered in tiers.go checks only against tiers it keeps. gateslot validation (internal/gateslot/tiers.go:329) allows a non-transitive covers chain, so the case is reachable from config."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/cardtiers.go:104
    summary: the board entry asks for the tier1 tests, but the eligible closure takes every declared, non-manual, targetable tier above tier0, so a card that edits a non-manual tier2 test file starts a tmux-server run at its own card gate
    fix: "Two choices for the run's parent: accept the widening to every eligible tier above tier0, or restrict the eligible closure in withEditedTiers to tier1 and update the file header, the withEditedTiers doc comment, doc.go's `# Edited tiers` section and the TestWithEditedTiers rows that expect tier2 or tier5 shares."
---

### [MEDIUM] A guard test of an edited tier runs twice

**Location:** `internal/gatecli/scope.go#listedPackages`

**Issue:** `listedPackages` (scope.go:487-510) builds the packages each tier's listed runs cover from `keptTiers` alone, though `computeScope` calls it after `withEditedTiers` (scope.go:322-323).
`scanGuards` (guardscan.go:53) then counts a guard test of an edited tier inside the edited share as left out.
Under a `--card` call whose guard tiers are unrestricted, the test runs in the edited tier's run and again by name in the guard step.
The diff's own integration step pins the double run: it expects tier1 over `./consumer` and the guard step's `./consumer -run ^(TestConsumerGuard)$`, where `TestConsumerGuard` is a tier1 test of that package.
Found independently by the code-correctness and code-affected-set lenses and by the handler.

### [MEDIUM] A support or tier0 test-file edit selects no higher tier

**Location:** `internal/gatecli/cardtiers.go#withEditedTiers`

**Issue:** The board entry asks to run "the tier1 tests of the packages whose test files the card edits".
The diff instead takes each edited file's own tier from `testFileTiers`.
A support `_test.go` file, which by PATTERN-test-speed holds no test function and names no tier, reads as tier0 through `impactset.FileTier`, so editing the fixtures or helpers the package's tier1 tests use adds no tier1 run.
That is the kind of edit most likely to break a table-driven integration test the card's search missed, the case behind the entry.
The doc's Bound line states the narrower reading, but the entry does not license it.
Raised by the handler and by the code-scope lens at LOW; kept at MEDIUM because it leaves part of the requested behaviour unbuilt.

### [MEDIUM] The vet-does-not-count assertion is gone

**Location:** `internal/gatecli/tiers_test.go:341`

**Issue:** Before the diff, the `--card` vet step of `TestGateTest_CardScope` expected tier1 in the not-run line "since its vet run does not run the tier".
That step now runs tier1 as an edited tier, so its line leaves tier1 out and no longer checks the vet rule.
No other test holds it: `TestTierNumbers` (tiers_test.go:707) tests `tierNumbers`, the `wantOtherTiers` rows of `TestPlanTierRuns` plan no vet run, and the integration step at scopes_integration_test.go:1079 plans none either.
The commit carries no `Loosened-Check:` trailer.

### [MEDIUM] The plan spec and PATTERN-test-speed describe the old card gate

**Location:** `contracts/specs/loom-plan-spec.md:340`

**Issue:** The spec's Per card bullet says the call "runs every tier the key lists over them alone" and "does not test the rest of the module or the tiers the key leaves out".
PATTERN-test-speed's tier table says tier1 "runs in the keys that list it".
Both now miss the edited-tier run the diff adds, and the diff updates neither.

### [LOW] Non-transitive covers drop a package from every edited run

**Location:** `internal/gatecli/cardtiers.go:132`

**Issue:** The covered-package pass deletes a package from a lower tier whenever any higher edited tier that covers it holds the package, before that higher tier's own share is reduced.
With tier2 covering [1], tier3 covering [2] and package `a` edited in tiers 1, 2 and 3, only tier3 runs `a`, and tier3 does not run tier1's tests.
`dropCovered` avoids this for listed tiers by checking only against kept tiers.
LOW because the config is unusual and the batch gate still runs the tests.

### [LOW] The selection widens past tier1

**Location:** `internal/gatecli/cardtiers.go:104`

**Issue:** The entry names tier1, the integration tier.
The diff runs every eligible tier above tier0, so a non-manual tier2, which needs a real tmux server, now runs at a card gate whenever the card edits its test files.
The summary justifies the general rule, but the entry does not ask for that cost; the choice is the parent's.

## Rejected

- The code-affected-set lens's claim that `tiers_test.go:714` still holds the vet-does-not-count rule: that entry is in `TestTierNumbers`, which tests `tierNumbers`, not `notRunTiers`.
- Leaving the board entry's related symptom, the long target list, alone: the entry raises it as something that could be done, outside gate code, and the change description says it is left out.
- An edited tier's narrowed run dropping that tier from the not-run line: the change description declares the choice, and the line already counts a narrowed listed tier as run.
- The move of `tagTiers` and `tagAddsFile`: they moved verbatim with their `go/build` import, their one caller is unchanged, `scope.go` is 981 lines, so dropping its ratchet entry is required, and the other grown files stay under the cap.
- The `Root-Cause:` trailer: it names the defect in `planTierRuns` that the diff removes.
