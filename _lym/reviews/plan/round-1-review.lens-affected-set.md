```yaml
lens: affected-set
outcome: reported
```

Lens affected-set: for each output, string, field or behaviour a card changes, find what reads or asserts it and whether a card covers it.

**Per change: what reads or asserts it, and which cards cover it**

- **Card 9, `Farm.ReleaseDown` keeps the farm from taking runs.**
  - Readers: `State.DownReason` (`internal/farmlisten/state.go:127`) and its callers, the status at `internal/gatecli/farm.go:475`, `farmthrottle.go:359` and `farmssh.go:378`. The lease refusal `hub.newRelay` (`internal/farmlisten/relay.go:119`) reads `held.farm.Down` directly. `listenerLeaser.Farm` (`internal/gatecli/farmroute.go:68`) reads neither.
  - Card 9 covers `DownReason` only. It misses `hub.newRelay`.
- **Card 9, `greetAs` re-signed.** Its callers are 3 calls in `internal/farmlisten/update_test.go`. Card 9 covers them.
- **Card 9, new `Options` and `State` fields.** `runFarmListen` (card 10) covers the options. `State` has no reflective test (`state_test.go`). Covered.
- **Card 7, Hello fields.** Readers:
  - `TestDecodePairing`, which card 7 covers;
  - the `want` Hello at `internal/farmserve/serve_test.go:333`, which still holds because the new fields are `omitempty` and farmserve sets none;
  - `greet`, which card 9 covers.
- **Card 7, `updateProbeBound`.** Its one use is `internal/farmserve/update.go:432`. Card 7 covers it.
- **Card 6, the quarry probe verb.** Readers:
  - `cli.go`'s Long and file comment and `cli_test.go`, which card 6 covers;
  - the header (line 1) and the comment at line 39 of `internal/quarrycli/verbs_test.go`, which say "the four verbs";
  - `docs/overview.md:1332`, which lists `lym quarry toc|glyphs|resolve|expand`.
  - No card covers the last two.
- **Card 5, `lym machine release`.** Readers:
  - machinecli `doc.go`, `cli.go`'s comment and PATTERN-cli-cobra, which card 5 covers;
  - `TestCLIForm_EveryCommand`'s `useArgToken` form (`cmd/lym/clitree_test.go:296`), which card 5's spelled Use breaks;
  - `docs/overview.md:399` (the machinecli package line) and `:1165–1174` (the machine verbs), which no card covers.
- **Card 10, `replace-listener` and `KindReleaseRefused`.** `farmCmd`, gatecli `doc.go`, the overview's farm verbs and the comment above `importantKinds` are covered. No test outside `hubevents` enumerates the kinds.
- **Card 2, new package `internal/lymrelease`.** The `docs/overview.md` package tree (the `internal/` lines, e.g. `:323`, `:325`, `:399`) gives every internal package a line. No card adds one for `lymrelease`.
- **Card 1, release key in the credential directory.** Two comments name what that directory holds: `CredentialDirName`'s doc (`internal/lymdirs/dirs.go:26`, "lym's token files: GitHub's token cache and the Slack token file") and `internal/lymdirs/doc.go:12`. Card 1 edits neither and says `doc.go` stays.
- **Card 4, mirror move.** The `main_test.go` header, `allowedLinkCalls` and PATTERN-lym-files' links section are covered.
- **Cards 11 and 12, `programs(dev)` and the package doc move.**
  - `run`, `TestBuildCommand_FarmIsStatic` and `TestInstallPrograms` are covered.
  - `TestLdflagsPath_MatchesBuildinfoChannel` and `TestLymMainPackage_MatchesModulePath` parse `main.go` for the `-X` literal and the constant, not its package comment, so the move holds.

**Findings**

1. **BLOCKING, consistency.** Card 9 (`internal/farmlisten#State.DownReason`): the release down cause doesn't reach the lease refusal.
   - The card claims a farm with `ReleaseDown` "takes no run of the hub" because `DownReason` names it first.
   - But the lease is refused only in `hub.newRelay`, which reads `held.farm.Down` (`internal/farmlisten/relay.go:119-121`). `DownReason` feeds only status and throttle output (`gatecli/farm.go:475`, `farmthrottle.go:359`, `farmssh.go:378`).
   - So with `ReleaseDown` set and `Down` empty, runs still lease to the farm. `TestDownReason`'s new row would pass anyway.
   - Fix: card 9 also edits `internal/farmlisten#hub.newRelay` to refuse on `ReleaseDown`, and a row of `TestAnOfferedReleaseIsInstalled` asserts a refused lease.
2. **LOW, design.** Card 6 (`internal/quarrycli#Command`) misses two places that still count four verbs:
   - `internal/quarrycli/verbs_test.go:1` and `:39` say "the four verbs";
   - `docs/overview.md:1332` lists `lym quarry toc|glyphs|resolve|expand` as read-only queries.
3. **LOW, consistency.** Card 5 (`internal/machinecli#newCommand`): the verb spelled `trust &lt;machine&gt; &lt;public key&gt;` fails `TestCLIForm_EveryCommand`. Its `useArgToken` (`cmd/lym/clitree_test.go:296`) only admits `&lt;[a-z0-9-]+&gt;` tokens. Fix: name `&lt;public-key&gt;` in the card.
4. **LOW, design.** Cards 5 and 2 leave `docs/overview.md` unedited:
   - the machinecli package line (`:399`) and the machine verbs paragraph (`:1165-1174`) gain no `lym machine release key|trust`;
   - the `internal/` package tree gains no `internal/lymrelease` line.
   - Fix: card 5 Extends `docs/overview.md` with the verbs, and card 2 adds the tree line.
5. **LOW, consistency.** Card 1 (`internal/lymdirs#ReleaseKeyFileName`): `CredentialDirName`'s doc (`internal/lymdirs/dirs.go:26-28`) and `internal/lymdirs/doc.go:12` say the credential directory holds lym's token files: GitHub's token cache and the Slack token file. Card 1 puts the release private key there and states that `doc.go` stays. Fix: card 1 edits `internal/lymdirs#CredentialDirName` and `internal/lymdirs/doc.go` to name the release key.

**Tool calls**

1. Grepped for state-field tests, farm subcommand enumerations, command-tree walkers, hub event kind users and Hello literals: what reads the changed outputs beyond the manifest.
2. Read `cmd/lym/sandbox_coverage_test.go` and the verb tables: whether new verbs need coverage entries.
3. Grepped the CLI tree tests, machinecli's `cli_test`, and the overview's machine and quarry verb text: verb enumerations the manifest lacked.
4. Read `cmd/lym/clitree_test.go:85-175, 300-345`: what the tree walk and form test assert on new commands.

I created no throwaway repository.
