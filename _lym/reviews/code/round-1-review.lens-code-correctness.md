```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Functions and branches**

| Function or branch | Input run | Result |
|---|---|---|
| `importersOf` (`changereach.go:344`) | empty `own` | returns nil and prints nothing. Correct |
| `importersOf` | the same module twice, with overlapping targets | `byDir` merges them and `DependentPackages` dedupes. `packagesOutside` drops the own packages. Correct |
| `importersOf` | `DependentPackages` fails, or ctx is cancelled | warns, prints to stderr, adds no vet run. A cancelled ctx is reported as "cannot list", and `preTierExpiry` refuses later. Correct, as documented |
| `packagesOutside` | `./lib` against `lib` | `path.Clean` makes them equal. Correct |
| `packagesOutside` | target `./internal/x/...` | matches no package, so every impacted package is vetted again, including ones the targets already run. Wasted compile, nothing wrong |
| `goPackagesScope` ownOnly card path (`scope.go:358`) | the card key, with `own` holding the cards' packages and the main packages | importers are all dependents except `own`. The batch key (not ownOnly) gets none, and its tier0 already runs the dependents. Correct |
| `goPackagesScope` changedOnly | two derived groups | `changed` gathers both, and `importersOf` merges them per directory. Correct |
| `goPackagesScope` changedOnly | `fold.Whole` | returns before computing importers, and the whole run compiles everything. Correct |
| `goPackagesScope` changedOnly | a group whose own targets are Whole while the fold is not whole | that group adds nothing, and its tiers run whole. Correct |
| `targetsReach`, error and stop branches | no Go extras; merge-base error; no parent; a guard-scan error from `DeriveTargets`; any other error; `impacted.Whole` | each widens nothing and prints its notice, and the guard-scan error refuses. Correct |
| `targetsReach` | impacted set holds only Markdown, or no module equals `moduleKey(root, guardDir)` | widens nothing and prints nothing. Acceptable |
| `targetsReach` | targets that already hold a recording test's package, or `./...` | the recording test runs again in the guard step. `ranWhole` does not hold for a targets scope. A duplicate run, nothing wrong |
| `recordingTests` | `./a` | key `a`, matching `scanGuards`' module-relative keys. Correct |
| `recordingTests` | `.` | key `.`. Correct |
| `recordingTests` | missing dir, unparsable file, a tier2 test, `TestMain` | each is dropped. Correct |
| `recordingTests` | a test that replays through a helper defined in another test file | missed. See finding 1 |
| `importsRecordingKit` | full import path `github.com/Knatte18/loomyard/internal/testkit/tmuxrec` | suffix match. Correct |
| `scanGuards` merge (`guardscan.go:120`) | a recording test that is also a guard test | `GuardTest` has only `Name` and `Tier` (`gatecore/guards.go:15`), so the dedupe works |
| `scanGuards` merge | a held recording test | `withoutHeld` drops it |
| `scanGuards` merge | an undeclared tier1 | refused like a guard group. Consistent |
| `planTierRuns`, importer vet run (`tiers.go:251`) | number 0 with `vetStep` set | `notRunTiers` ignores it, and `ranWhole(0)` only holds when the real tier0 is whole. The green fingerprint carries `VetStep` (`green.go:592`). Correct |
| `unrunEditedTestLines` | changes not read | nil. Correct |
| `unrunEditedTestLines` | nested module with target `.` | key `nested`. Correct |
| `unrunEditedTestLines` | deleted or unparsable file | nothing named. Correct |
| `unrunEditedTestLines` | the same name from two files | `Compact` after sort. Correct |
| `unrunEditedTestLines` | a manual tier | skipped. Correct |
| `unrunEditedTestLines` | a tier counted as run whose run does not hold the test's package or skips the test | wrong output. See finding 2 |
| `unrunEditedTestLines` | a tier1 guard test that the guard step ran | wrong output. See finding 3 |
| `tierTestsCall` | `-C nested` with target `.` | correct |
| `tierTestsCall` | command with no targets | `--tier N`, which is not refused because the command takes no targets. Correct |
| `tierTestsCall` | tier2 command with `{targets}` but no `{args}` | prints a call the verb refuses. See finding 4 |
| `missingCapabilitySkip` | the actual `smoke_broker_test.go:123` and `farmkit.go:38` skip texts | both match, and no other skip text in the tree holds either phrase. Correct |
| `run.go` card branch | failing card call | the unrun lines print. Non-go hubs have `changesRead` false, so nothing prints. Correct |

**Findings**

1. **MEDIUM, design.** `internal/gatecli/guardscan.go:79` `importsRecordingKit` / `recordingTests` only selects a test whose own file imports a recording kit. In `internal/landingshed`, one of the two packages the Goal names, `TestPRReview_Call` (`prreview_test.go:159`, helper call at 767) and `TestPRReview_Wait` (`prreview_wait_test.go:137`, helper call at 75) replay `session-start-stop` through `newPRSessionWorld`. That helper is defined in `prreview_session_test.go:94` and calls `tmuxrec.PlaySession` with an `Unanswered` check at cleanup. Neither of their files imports tmuxrec, so a stale recording that only these tests replay passes `--guards` with a target. Evidence: `prreview_session_test.go:94-101`, `prreview_test.go:767`, `prreview_wait_test.go:75`.

2. **LOW, design.** `internal/gatecli/cardtiers.go:132` `unrunEditedTestLines` decides unrun only by tier number (`notRunTiers`, `tiers.go:665`). Two cases go unreported:
   - A changed test of a tier that a listed run covers, in a package that run does not hold. Example: the batch key's `ownPackageTiers` runs tier1 over the cards' packages alone (`scope.go:378-383`), so a changed tier1 test in a dependent package of the scope is not named.
   - A `//lym:only`-held test that the listed run skips.

   The stated goal, that a card gate is never read as having run a test it did not run, does not hold in these cases. Evidence: `scope.go:378-383`, `tiers.go:665-672`.

3. **LOW, design.** `internal/gatecli/cardtiers.go:132` names a tier1 test as "this call does not run" even when the call's guard step ran it. `notRunTiers` excludes guard runs (`tiers.go:670`), but the card guard step runs a scope package's guard test whose tier no listed tier is or covers (`stepsdoc.go` Guard step section). A changed tier1 guard test is then reported unrun whenever the edited tier1 run is not planned, for example under `--no-carry` or with `carry: false`. Evidence: `tiers.go:670`, the guard-step section of `stepsdoc.go`.

4. **LOW, design.** `internal/gatecli/cardtiers.go:170` `tierTestsCall` falls back to `lym gate test --tier N` with no package when the command lacks `{args}`, even if it holds `{targets}`. For tier2 (`gateslot.TmuxTier = 2`, `startedlines.go:19`), `tmuxTierRefusal` (`run.go:422-430`) refuses a run agent's call that names no package when the tier's command takes targets. The printed way forward is therefore a refused call. Naming the package without `-run` would be accepted. Evidence: `cardtiers.go:170-171`, `run.go:422-430`.

Outside my lens (comment staleness): the `vetStep` field comment at `tiers.go:63` still says the vet run is over a --card scope's packages only.

Tool calls:
1. `scope.go` `computeScope`/`goPackagesScope`, `green.go` `moduleKey`, and the `changesRead` writers: the manifest did not cover the ownOnly path, the batch key's split, or where `changesRead` is set.
2. `tiers.go` `ranWhole` and every `vetStep`/`scopeVet` use: needed to check that a tier0 vet run does not collide with the tier0 run.
3. `gatecore.GuardTest` fields, `coreGuards`, and `gateslot.TmuxTier`: needed to check the merge dedupe, the guard directory key format, and which tier is the tmux tier.

I created no throwaway repository.
