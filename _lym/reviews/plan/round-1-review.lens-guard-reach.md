```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: for each guard, refusal or branch the cards add, I checked whether a real entry point can reach it and whether the site it guards recurs on a path no card guards.

**Per guard, reachable or not**
- Card 1, `tiercheck.Require` failing an unparsable value: reachable through the tier variable. `RequiredTier` accepting either import path: reachable, since every tier reader goes through it (`internal/tierlint/lint.go:116`, `cmd/lym/tierpurity_test.go:199`).
- Card 2, each `networkModuleFailures` row: reachable from the real go.mod files and from fixtures. The quarry/tree-sitter row is not covered by the "module lym does not require" row, because the root requires `github.com/Knatte18/quarry v0.8.0` (root `go.mod`).
- Card 3, `testMainKitOf` failing a lym package that calls `testmain.Main`: reachable, since `lymnet/testkit` is not internal to the module. The hermetic token, temp and link branches for `lymnet/` paths: reachable, because unrooted walks already enter `lymnet/` (`scankit.go:267-270`) and `skipDirNames` does not hold it (`scankit.go:46-54`).
- Card 4, `tempdir.Make` refusing an empty base: a fail-loud wiring guard, exempt. `openRoot` refusing a root that is not a real 0700 directory: reachable when another process made `lymnet-<uid>`. The return-the-parent-root branch: reachable through re-executed helper binaries. `run` refusing a positional argument: reachable (card 6's test passes one). `killLeftovers`: reachable through card 4's tier1 test.
- Card 5, the missing-lock-directory read, the undecodable-file abort and the `mutate` error abort: all reachable.
- Card 7, `links.Create` refusing an existing path: reachable through its test only; the farm-layer part adds the production caller, as the shared decision `what-waits-for-later-parts` records. No finding.
- Card 11, `Machine.TempDir`: every production builder that installs (`internal/gatecli/farm.go:233`, `cmd/lym/farmownuser.go:121`) is re-pointed by the card. No nil path reaches `installParts`.
- Card 17, `NestedModules` parse error turned into a whole fallback: reachable only when it runs before the root listing (finding 1). The nested `go.mod`/`go.sum` fallback and the fallback for a nested module that cannot be listed: reachable.
- Card 18, `nestedModuleDirs` for a go.mod that does not parse: reachable on a whole run after card 17's fallback. `splitNestedTargets`, including its absolute and `/...` forms: reachable from explicit targets with no `-C`. The card's change to `withRerootedTargets` is needed: today it rebuilds each invocation's targets from the whole `request.targets` (`internal/gatecli/targetpath.go:24`). Nested invocations still match in `invocationHolds` (`internal/gatecli/cardtiers.go:230-241`).
- Card 19, `wholeBase` returning no base when the root alone is whole: reachable, for example after `lym gate test ./...`.
- Card 20, `worktreeModules` erroring on a go.mod that does not parse: reachable on a lease. No other reader of `go.sum` on the farm path: farmserve only appends `-mod=readonly` to `GOFLAGS` (`internal/farmserve/doc.go:497`, `internal/farmserve/language.go:157`).
- Card 21, `testkitFindings` import rule and its `os/exec`/`spawn`/`gitstore` rule: reachable over `SourceRoots`. The `bannedTokens` additions: reachable in tier0 module test files.
- Card 22, the owner-guard rows: reachable. Both allowlist entries match moved files (`internal/peerengine/policy.go:122` `MarshalIndent` plus a write; `internal/peerengine/offer.go:90` `Marshal` plus key writes), so neither goes stale. No other moved production file both encodes JSON and writes: `internal/lymrelease/manifest.go:48` only encodes, and `internal/testkit/releasekit/releasekit.go:159` only writes. The process-start row has an unguarded recurrence (finding 2).

**Findings**

1. **LOW · design · card 17 (`plan:internal/impactset#NestedModules`, `internal/impactset#deriveTargetSet`)** — The new branch that turns a root go.mod that does not parse into a whole fallback can occur only if `NestedModules` runs before the root `go list`. The card does not fix that order. Run after the root listing, `go list ./...` has already failed on the same file, and the existing "go list failed" fallback fires first, so the new branch never runs.
   - Evidence: `internal/impactset/derive.go:56-76` and `internal/impactset/targets.go:91-97`.
   - Fix: state that `deriveTargetSet` reads `NestedModules` before it lists any module, or drop the claim and keep the existing `go list` fallback.

2. **LOW · design · cards 6 and 22 (`plan:lymnet/spawn#Command`, `plan:cmd/lym#networkOwnerFindings`)** — The process-start row fails `exec.Command`, `exec.CommandContext`, `os.StartProcess` and `syscall.ForkExec`. A module file can still call `spawn.Command` and start the returned `*exec.Cmd` itself with `Start`, `Run` or `Output`, unlogged. Card 6 places the logging duty only on "a caller outside the module", and no row or stated bound covers this path.
   - Evidence: card 6 Intent ("A caller outside the module that starts it itself logs the start and the end"); card 22's table and its bound paragraph; `internal/peerengine/ssh.go:30`, the precedent of an unstarted command handed out.
   - Fix: card 22's file comment names this bound beside the variable-program one, or card 6 makes `spawn.Command`'s doc say that a module caller starts it only through `spawn.Run`.

**Tool calls**
- Grep for JSON encodes, file writes and exec calls in the moved production files: the manifest had their imports but not the per-file call sites card 22's rows judge.
- Grep for go.sum and `GOFLAGS` readers in farmserve and farmlisten: to find whether the farm side reads go.sum anywhere card 20 does not cover.
- Grep for gatecli target validation and rerooting: to find any upstream check before `splitNestedTargets`.
- Read `internal/gatecli/cardtiers.go` 205-260, `internal/gatecli/targetpath.go` 1-95 and `internal/gatecli/tierrun.go` 120-135: how explicit targets are rerooted and matched, one hop past `scopeInvocations`.
- Grep for `lymrelease.Machine` builders and `Install` callers: to check whether a nil `TempDir` can reach `installParts`.

I created no throwaway repository.
