```yaml
lens: affected-set
outcome: reported
```

**Per change — affected set and covering cards**

- **C1 `ProtocolVersion` 1→2.** Readers: `farmserve/dial.go:115` (Hello), `farmlisten/state.go:55` (`Farm.Protocol`), `farmserve/serve_test.go:286`, `farmlisten/run_test.go:37,188` — all read the constant, none a literal. Covered: no outside edit needed.
- **C1 new frame types / messages.** Readers: `TestDecodePairing`, `TestMux`. Covered by card 1.
- **C3 `identityOf` signature.** Readers: `Running`, `OfFile`, `TestIdentityOf`. Covered by card 3.
- **C4 `PrebuildLym` signature.** Callers: `gatecli/tierrun.go:588` (`runInvocations`), `gatecli/copies.go:68` (`runTierCopies`); `cmd/testtiming/prebuild_integration_test.go:20` only names a test, no call. Covered by card 4.
- **C5 `FarmRAMRootDir` value.** No reader outside lymdirs. Covered.
- **C5/C6 `cmd/lymfarm` modes and flags.** Readers: `cmd/lymfarm/main.go` package comment, `docs/overview.md:298` ("whose `serve` mode"), `PATTERN-cli-cobra.md:41` (names no mode). Covered by cards 5, 6, 13.
- **C7 dial loop now starts runners.** Readers: `farmserve/dial.go:33` ("It spawns nothing"), `PATTERN-daemon-wakeups.md:126-129` (dial-loop bullet: "it spawns nothing"), `farmserve/doc.go` dial-loop section, `testOnlyCodeAllowed`. Card 7 covers doc.go (Extends), allowlist, new wakeups bullet — misses the dial-loop bullet and `dialLoop` comment.
- **C8 hold rule replace-per-machine → one-farm-at-a-time.** Readers: `farmlisten/doc.go:8`, `farmlisten/run_test.go:196` (`ASecondConnectionOfAMachineReplacesTheFirst`), `gatecli/doc.go:372` ("It holds one connection per farm that proves it holds the hub's token"), `farm_integration_linux_test.go:281`, `server_linux_test.go:42` (both still hold under the new rule). Card 8 covers farmlisten doc and test; misses `gatecli/doc.go:372`.
- **C9 listener socket and drain.** Readers: `farmlisten/doc.go` (card 9 Extends), `gatecli/doc.go:371-383` listen paragraph (lists the listener's refusals and life). Gatecli doc missed.
- **C10 report grouped by host, `no_verdict_runs`.** Readers: `runReportVerb`, `TestGateReport`, `reportCmd` Long, `gatecli/doc.go:750-758` ("prints one row per slug and gate key", the row's fields). No consumer in `shedrecipe` or `adoptcli` reads report rows (checked). Card 10 covers all but `gatecli/doc.go`.
- **C10 `Wait.Host`.** Readers: `loomcli/reviewstatus.go:85` (`ReadWaits`), unaffected in behaviour. Covered.
- **C10 `Outcome` "no-verdict".** Readers: `runReport`; `longWait`/`ranEveryListedTier` in `detachfront.go`; no other `RunRecord.Outcome` reader in gateslot/gatecli/loomcli/verifytree. (Behaviour of detachfront readers left to handler/focus.)
- **C13 `lym gate status` keys.** Readers: `farm_test.go:80`, `farmStatusDoc`/`waitFarmStatus` in `farm_integration_linux_test.go`, `statusCmd` Long, `docs/overview.md`, `gatecli/doc.go:346-348,385` (describes `held` entries and "The `farm` object … holds the listener's `address`, whether it is `live`, and its `farms`"). `landingshed/verifygate.go:383` is unrelated (pr-review result status). Card 13 covers all but `gatecli/doc.go`, which it lists only under `Uses`.
- **C12 `startFarmListener` gains the start lock.** Callers: `pair.go:119`; `TestFarmPair` (`pair_integration_linux_test.go:236-242`) still holds. Covered.
- **C2/C7 gitrepo pins, `unboundedWaitFiles`, `testOnlyCodeAllowed`.** Covered by cards 2, 7, 9.

**Findings**

1. **MEDIUM / consistency** — `internal/gatecli/doc.go` (cards 8, 9, 10, 13; none edits it). Four passages of the package doc describe behaviour these cards change: the listen paragraph at line 372 ("It holds one connection per farm that proves it holds the hub's token", falsified by card 8's one-farm rule and card 9's socket/drain), the Report section at lines 750-758 ("prints one row per slug and gate key" and the row's fields, falsified by card 10's host split and `no_verdict_runs`), and the status paragraphs at 346-348/385 (`held` entries; `farm` object of `address`/`live`/`farms`, falsified by card 13's `host`, `up`, `reason`, `holders`, `queue`, `refused`). Card 12 lists the file under `**Extends:**` (add-only) and card 13 under `**Uses:**`; no card holds it under `**Edit:**`, and each card updated only its own Long text. Fix: move `internal/gatecli/doc.go` from card 12's Extends to Edit, or add it under Edit on cards 8/9, 10 and 13 naming the three passages. Evidence: `internal/gatecli/doc.go:346-348,372,385,750-758`; `_lym/plan/12-gatecli-farm-routing.md` (Extends), `_lym/plan/13-gate-status-farm.md` (Uses).
2. **LOW / consistency** — card 7 makes the farm server's held-connection serve start a runner process per run, but the `PATTERN-daemon-wakeups.md` bullet for the farm server's dial loop ("it spawns nothing"), which card 7 lists only to add a new bullet, and the `dialLoop` doc comment in `farmserve/dial.go:33` ("It spawns nothing"), which no card edits, are left stale. Fix: card 7's Intent rewrites that bullet and lists `internal/farmserve#dialLoop` under Edit, or states the runner start as event-driven and outside the loop's wakes. Evidence: `pattern/PATTERN-daemon-wakeups.md:126-129`, `internal/farmserve/dial.go:31-33`.

Tool calls:
1. Grep of protocol-version, `FarmRAMRootDir`, `PrebuildLym(` and lymfarm-mode readers repo-wide — the manifest held no callers/tests of those symbols.
2. Grep of `.Outcome`, hold-rule ("replaces") and `.Farms` readers — to find record-outcome and listener-farm-list readers beyond the pre-read.
3. Grep of gateslot/gatecli/loomcli/verifytree outcome/rerun readers plus reads of `gatecli/doc.go` listener and report sections and the pair test — doc text was not in the manifest.
4. Grep of report-row and `gate status` readers and lymfarm mentions in docs/PATTERN — consumers outside gatecli.
5. Read of the `landingshed/verifygate.go`/`adoptcli/check.go` hits and `PATTERN-cli-cobra.md:38-46` — to confirm whether those matches read the changed outputs.
6. Grep of farm integration/server/pair tests for reconnect/restart cases depending on the old hold rule.
