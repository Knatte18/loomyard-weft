```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked test seams and tier tags, doc text the card falsifies, and card order against the gate.

**Per card: each invariant checked, held or broken**

- **Card 1**
  - Tier tags: held. The new tiergate rows stay in existing tier0 tests.
  - Card order: held. It is the root of the chain, and `tiertags` and `tierpurity` read tiers through `RequiredTier`.
  - Doc text: broken. Comments that say every test opens with `tiergate.Require` go stale, and no card lists them (finding F1).
- **Card 2**
  - Card order: held. It comes after card 1, and the later go.mod changes of cards 4, 8 and 15 follow the versions-and-go-sum decision.
  - Dependencies: held. `golang.org/x/mod` is already required by the root (`go.mod:21`), and `internal/impactset/modulepath.go` already imports `modfile`.
- **Card 3**
  - Card order: held. The scans see the module owners before card 4 creates them.
- **Card 4**
  - Tier tags: held. The tier1 `TestALeftProcessFailsThePackage` sits in a file of its own, and the other tests are tier0.
  - Card order: held. The hermetic and tmux-isolation scans pass through card 3, and the tier lint through card 1.
  - Tier purity: held. No tier0 file is planned with a banned token; the import path `.../lymbin"` does not match `lymbin.`.
  - Test-only code: held. `tempdir.NewRun`'s only caller is `testmain`, which becomes test support at card 23 (`testSupportPackages`, a root of the analysis per `cmd/lym/testonlycode_linux_test.go:150-157`), and before card 23 the guard skips non-loomyard paths (`:154`, `:169`).
- **Card 5**
  - Tier tags: held (tier0).
  - Card order: held (after card 4).
- **Card 6**
  - Tier tags: held (tier1, one test).
  - Card order: held. The spawn scan does not cover `lymnet` until card 21, which admits `spawn.go`.
- **Cards 7, 8 and 9**
  - Tier tags: held.
  - Test-only code: held. They are invisible to the guard until card 23 lists their temporary entries.
- **Card 10**
  - Leaf import sets: held. `PATTERN-leaf-packages` names `lymdirs` only as an allowed import, and `scankit.ImportGraph` holds only loomyard paths.
  - Doc text: held. Card 10 edits `lymdirs/doc.go` and the `docs/overview.md` "zero-import leaf" line.
- **Card 11**
  - Seam: held as far as I saw. No reflective test over `lymrelease.Machine` appears in context.
  - Doc text: broken. The new `internal/netstate` gets no `docs/overview.md` tree line and no `doc.go` (finding F2).
- **Card 12**
  - Tier tags: held. The file stays tier3 and `tierpurity` does not police tier3.
- **Card 13**
  - Doc text: held. The only non-import mentions of `internal/farmcore` are `pattern/PATTERN-leaf-packages.md:194` and `docs/overview.md:326`, and card 13 lists both.
  - Card order: held. Card 4 comes after cards 1 and 3.
- **Card 14**
  - Card order: held. It runs after cards 5, 6, 7, 10, 11 and 12, needs no third-party module, and `farmkit` importing `netkit` passes today's testkit scan.
  - Stale fslink allowlist entry: held. Card 14 removes the mirror entry.
- **Card 15**
  - Card order: held. It runs after cards 13 and 14.
  - Stale spawn allowlist entry: held. Card 15 edits it for `ssh.go`.
- **Card 16**
  - Remaining readers: held. A repository grep finds the twelve names only in the moved packages, `lymdirs` and `PATTERN-lym-files.md`, and card 16 lists the last two.
- **Card 17**
  - Tier tags: held (tier0 and tier1 tests named).
  - Doc text: `impactset/doc.go` is listed. The stale `RequireImportPath` comment is covered under F1.
- **Cards 18 and 19**
  - Doc text: held. Each lists `gatecli/doc.go`, and card 19 also lists the gatecore comments.
  - Seams: held. No reflective seam test over `scope` or `greenRun` appears in context.
- **Card 20**
  - Doc text: held. It lists the farmlisten and gatecli docs, the `langtable` and `farmwire` comments and `docs/languages.md`.
- **Card 21**
  - Doc text: held. It lists `testkit/doc.go` and `PATTERN-test-isolation.md`.
- **Card 22**
  - Tier purity: held. Its tier0 table names banned tokens, and the card adds the `allowedSpawners` entry.
- **Card 23**
  - Doc text: held. It lists `PATTERN-test-only-code.md`.
  - Allowlist: held. The listed temporary entries match cards 7–9.
- **Cards 24 and 25**
  - Doc text: held. Both list `PATTERN.md`, and they list `pattern/PATTERN-file-length.md` and `pattern/PATTERN-test-speed.md` respectively.

**Findings**

- **F1**
  - severity: LOW
  - class: consistency
  - location: `_lym/plan/01-module-and-tier-check.md`
  - summary: Card 1 lets a test that opens with `tiercheck.Require` pass the tier lint and the tier purity scan, but leaves stale the comments that say every test opens with `tiergate.Require`. No card lists those comments. The fix is to list them on card 1:
    - `cmd/lym/tiertags_test.go:1-2` and `:17`
    - `cmd/lym/tierpurity_test.go:2`
    - the `RequireImportPath` doc comment at `internal/impactset/guards.go:31` ("the test kit whose Require call opens every test function with its tier")
  - evidence: `cmd/lym/tiertags_test.go:2,17`; `cmd/lym/tierpurity_test.go:2`; `internal/impactset/guards.go:31-32`
- **F2**
  - severity: LOW
  - class: consistency
  - location: `_lym/plan/11-state-handed-in.md`
  - summary: Card 11 creates the lym package `internal/netstate`, but its Create list has no `internal/netstate/doc.go` (`PATTERN-code-conventions`: a package's doc.go documents that package). No card adds its line to the `docs/overview.md` package tree, which cards 10, 13, 14 and 15 each keep current for the packages they touch.
  - evidence: `docs/overview.md:326` (one tree line per internal package); card 11's Create list holds only `netstate#ReleaseDirs` and `netstate#PeerDirs`.

**Not verified (outside my tool budget, no finding raised)**

- Whether a lym function whose only production caller is in a moved package becomes unreachable once that package moves, which would fail the test-only code guard. Candidates: `proc.IsSpawnBusy`, `shell.Posix().Quote`'s use, `fsx.AtomicWriteBytes`.
- Whether `pattern/PATTERN-lym-release.md` or `pattern/PATTERN-gate-farm.md` name `internal/lymrelease` or `internal/peerengine` beyond the PATTERN files cards 14 and 15 list.

**Tool calls**

1. grep of `PATTERN-leaf-packages.md` and the tests for `lymdirs` import rules, to check whether card 10's new import of `lymnet/netdirs` breaks a leaf rule; the context lacked these.
2. Read of `internal/lymcwd/enforcement_test.go:225-300`, the literal-owner scan, to check whether netdirs literals trip it; the context lacked it.
3. grep of the test-only code guard's internals, to place `testSupportPackages` and its roots for cards 4 and 23; the context lacked it.
4. Read of `cmd/lym/testonlycode_linux_test.go:30-229`, to see how test-support packages root the reachability analysis; the context lacked it.
5. Read of `cmd/lym/tierpurity_test.go:28-99` (`bannedTokens`, `allowedSpawners`), to check the new tier0 files of cards 4, 21 and 22; the context lacked it.
6. grep for non-import `internal/farmcore` mentions and for the `x/mod` and `x/sys` requires, to check card 13's doc coverage and card 2's modfile import; the context lacked both.

I created no throwaway repositories.
