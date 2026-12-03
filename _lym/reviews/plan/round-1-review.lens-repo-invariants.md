```yaml
lens: repo-invariants
outcome: reported
```

Lens repo-invariants: I checked each card for the seam tests it must keep passing, its test files' tier tags, the doc and PATTERN text it falsifies, and whether it can pass its own gate after the cards before it. I found two blocking breaks, one medium and two low.

**Per-card checklist**

- **Card 1**
  - Held: the lymtemp leaf allowlist (stdlib + lock), the tier0 rows, and the `PATTERN-lym-files` Temp root text (listed on the card).
  - Broken: no exported way to make or hold a run directory under an area root. `newRun` is unexported and `lymtemp.Dir`/`MkdirTemp` only reach the process root, yet cards 6, 11 and 12 need one (Finding 2).
- **Card 2**
  - Held: `AreaDirName` is named in lymdirs, and the doc.go bound sentence is listed (Edit).
- **Card 3**
  - Held: pure members whose first caller comes on a later card. `PATTERN-test-only-code`'s guard is `//lym:only upkeep` and says "a card may therefore add a function that only a later card calls".
- **Cards 4, 5, 7 and 10**
  - Held: the same later-caller allowance.
  - Held: the runproc leaf allowlist (card 10 adds no import).
  - Held: the `PATTERN-child-processes` rule line (card 10 lists it).
- **Card 6**
  - Held: the ratchet entry is lowered, and `fileLengthFailures` requires the exact new count (`cmd/lym/filelength_test.go` "ListedShrankStillPastCap").
  - Held: `TestStripIdentityEnv_DropsNameParentAndRunMarkOnly` is an internal-package test and still reaches the moved function.
- **Card 8**
  - Held: no leaf constraint.
  - Weak: tier0 `TestHostProcesses` and tier1 `TestIsLymBinary` (which uses `lymbin`) share one package and no file is named (Finding 5).
- **Card 9**
  - Held: the Windows twins are untouched.
  - Weak: tier1 `TestAreaCapper` must sit in a file of its own (Finding 5).
- **Card 11**
  - Broken: it depends on card 1's missing run-directory export (Finding 2).
- **Card 12**
  - Held: registration and CLI-tree tests are named on the card.
  - Weak: `TestAreaCLI` (tier1) sits beside card 13's `TestArea` (tier2) and card 20's `TestAreaEngineSessions` (tier3) with no files named (Finding 5).
- **Card 13**
  - Held: order. It uses only cards 5, 8, 9 and 10, and `boot`/`start` from cards 11 and 12.
- **Card 14**
  - Held: no reflective test covers `reedengine.Geometry`, so the nil `BootArea` breaks no seam test.
  - Held: the ratchet is lowered again.
- **Card 15**
  - Held: the order before cards 17 and 21.
  - Held: `TestPersistentPreRunE_InstallsSeams` is on the card's Edit list. Its `selectorName` matches only `pkg.Name`, so the bare `installAreaSeams()` call needs a matcher change, which the card can make.
- **Card 16**
  - Broken: the `PATTERN-child-processes` `EndProcess` bullet enumerates its users and card 16 adds an unlisted one (Finding 4).
  - Weak: the `PATTERN-cli-cobra` interactive-handoff exception does not list `attach-client` (Finding 4).
- **Card 17**
  - Held: the lymcwd leaf allowlist, because the guard is a func seam with no import.
  - Held: hubregistry, machinecli, reedcli, slackcli and creelcli docs are on the card's Extends list.
  - Weak: the new tier1 test in a mostly tier0 `cmd/lym` package needs its own file (Finding 5).
- **Card 18**
  - Held.
- **Cards 19 and 20**
  - Held: no import cycle, since areaengine does not depend on the shuttle engines.
  - Held: the doc.go files are listed.
- **Card 21**
  - Held: the card itself avoids an areaengine import by installing the token through `cmd/lym`.
  - Broken: the overview's Shared Decision says githubclient imports areaengine directly, which the leaf allowlist forbids (Finding 3).
- **Card 22**
  - Held: creelengine and slackengine have no leaf allowlist.
  - Held: the `PATTERN-cli-cobra` deviations are listed.
- **Card 23**
  - Broken: an import cycle between areaengine and slackengine/hubgeom (Finding 1).
- **Card 24**
  - Held: `nilLegal` gains `Land.InsideArea`, and loomcli's wire test skips it through `envkit.NilSeams`.
- **Cards 25 and 26**
  - Held: the PATTERN.md line has no background link, as other entries have none, and the docs are listed.

**Findings**

1. **BLOCKING, design.** Location: `_lym/plan/23-area-slack-relay.md` (`supervisor.slackRelay`). Card 23 cannot compile.
   - The supervisor lives in areaengine. Its `presence` and `status` actions read relay configuration, relay state and bridges, and write presence in lym's credential directory. Those are slackengine's readers and writers, over paths `hubgeom.SlackGeometryOf` and `hubgeom.SlackMachine` build.
   - But slackengine imports areaengine (card 22's `forwardingOnIn` uses `areaengine.OpenBeneath`; card 23's `productionStarter` uses `DialInside`/`HostProc`), and hubgeom imports areaengine (cards 14, 18, 22). An areaengine → slackengine or hubgeom import is therefore a cycle.
   - Card 23 adds no seam through `SuperviseConfig`, and neither `areaengine#SuperviseConfig` nor `areacli#superviseCmd` is on its Edit list.
   - Evidence: `internal/slackengine/start.go:61-72` (starter), `internal/hubgeom/slackgeom.go:20-31` and `:50`; card 11's `SuperviseConfig` field list; the `go list -deps ./internal/areaengine` output, which holds neither slackengine nor hubgeom.
   - Fix: card 23 edits `SuperviseConfig` and `superviseCmd` to carry relay, presence and status funcs that areacli wires from slackengine and hubgeom.
2. **BLOCKING, consistency.** Location: `_lym/plan/01-lymtemp-area-root.md` (with cards 6, 11 and 12). No card can create the run directory TMPDIR is supposed to name.
   - Card 6 sets `TMPDIR`/`GOTMPDIR` to "a lymtemp run directory under the area root that the supervisor holds". Cards 11 and 12 take "the run directory it holds there".
   - lymtemp has no exported way to create or hold a run directory on an arbitrary `*Root`. `newRun` is unexported (`internal/lymtemp/run.go:45`). The exported `Dir`, `MkdirTemp`, `CreateTemp` and `Remove` (`internal/lymtemp/lymtemp.go:20-59`) work on the process root only, which the supervisor resolves from the host TMPDIR.
   - Card 1 creates only `AreaRootPath` and `OpenAreaRoot`, and cards 11 and 12 do not target lymtemp.
   - Fix: card 1 adds an exported run-directory creator (for example `(*Root).NewRun`).
3. **MEDIUM, consistency.** Location: `_lym/plan/00-overview.md`, Shared Decision "import direction and seams". It says "`hubgeom`, `githubclient`, `slackengine`, `battenshed` and the two engines import `areaengine` directly".
   - githubclient is a leaf whose allowlist holds only go-github, `x/sys/windows`, proc, pauserecord and standalonestate (`internal/githubclient/leaf_enforcement_test.go:18-28`). An areaengine import fails `TestLeafInvariant_AllowlistOnly`.
   - Card 21 installs the token through `cmd/lym` and needs no such import, so the overview contradicts its own card and steers an implementer into the leaf break.
   - battenshed is wired by battencli (card 24), not by a direct import.
   - Fix: drop githubclient and battenshed from that sentence.
4. **LOW, consistency.** Locations: `_lym/plan/16-area-attach.md` and `_lym/plan/26-area-pattern.md`. Two background texts card 16 falsifies are listed by no card.
   - `pattern/PATTERN-child-processes.md:52-53` enumerates `EndProcess`'s users (tender reap, the Hardener reaper). Card 26 adds `lym area stop`, but not card 16's attach, which ends what is left in an attach scope through `runproc.EndProcess`.
   - `pattern/PATTERN-cli-cobra.md:46-50`'s interactive-handoff exception lists only reed `attach` and `watchdog` and the `--watch` verbs. Card 16's `lym area attach-client` execs tmux, and the area branch of `lym reed attach` exits with the child's code. Card 22's `PATTERN-cli-cobra` edit names import deviations only.
5. **LOW, design.** Location: cards 8, 9, 12, 13, 17 and 20. The new tests span several tiers, but the cards name no file per tier.
   - `pattern/PATTERN-test-speed.md:25` says "The functions of one test file name one tier". At `:114-121`, a file of tier0 tests may hold no `lymbin` reference and no spawn.
   - Card 8 plans tier0 `TestHostProcesses` beside tier1 `TestIsLymBinary` (`lymbin.Build`).
   - areacli gets tier1 `TestAreaCLI`, tier2 `TestArea` and tier3 `TestAreaEngineSessions`.
   - proc gets tier1 `TestAreaCapper`, and `cmd/lym` gets tier1 `TestAreaHubRefusal` in a mostly tier0 package.
   - Fix: each card names a test file per tier.

**Tool calls**

1. Read `pattern/PATTERN-test-only-code.md`, grepped the tier-per-file rule in `PATTERN-test-speed.md`, and listed the leaf allowlists. The manifest had only a grep of `test-only-code` and none of the allowlists.
2. Read githubclient's allowlist, grepped reflective seam tests in the touched packages and the envelope-exception registry, and read the ratchet failure cases. None of these was in the manifest.
3. Grepped for reflective `reedengine.Geometry` tests and a Geometry-constructor scan, listed lymtemp's exported API, and checked the remaining leaf allowlists. The manifest lacked lymtemp's full export list and those tests.

I created no throwaway repositories.
