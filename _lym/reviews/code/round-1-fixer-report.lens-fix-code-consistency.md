```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set against its surroundings and twin sites.

**Sets left unchecked:** none. F12, F13 and F17 I checked from context only. The searches skipped `docs/research` and test files.

**Findings**

1. **MEDIUM, F9 twin** (`internal/gatecli/farmpeer.go:180-182`, `reapprovalSteps`). The own-user branch still says "run `lym peer serve on --own-user` and `lym peer offer %s`" with no `lym peer start`. That offer has no `--ssh`, so `offerDestination` refuses it on a runner whose record holds no SSH port. This is the case F9 fixed in the walkthrough and `ownUserOfferNote`.

2. **MEDIUM, F8 twin** (`internal/gatecli/pair.go:288`, `setupLine`). It still says "Run `lym peer start` in the farm machine's distribution, once both machines approve each other as peers". This is the approve-then-start order that the fix reversed in `docs/gate-farm.md`, `unlinkedWayForward` and `peerCause`, and on a new farm machine the offer that comes first is refused or names no destination. `pair_integration_linux_test.go:245` looks only for "Run `lym peer start` in the farm machine's distribution", so rewording the rest keeps it passing.
   - `internal/gatecli/farmssh.go:377-378` has the same order: "`lym peer approve` for this machine on the farm machine, then `lym peer start` there".

3. **LOW, F1/F15** (`lymnet/peerengine/windowssetup.go`, `farmHoldTitle = "lymfarm SSH"`). The F15 fix added a second literal equal to `earlierKeeperTask = "lymfarm SSH"` in the same const block, the repeated-literal defect that F1 raised as BLOCKING. The review's `fix` said to set it to the `earlierKeeperTask` value, so it should read `farmHoldTitle = earlierKeeperTask`.

4. **LOW, F5 twin** (`lymnet/farmserve/probe.go:156,181,198,217`). These way forwards still end at "run `wsl --shutdown` from Windows". Both `docs/gate-farm.md` passages about the same start-probe causes now add `schtasks /run /tn "lym farm logon"`, without which nothing brings WSL or the port proxy back.

5. **LOW, F1/F2** (`internal/peercli/start.go`, `kernelReleasePath`). The new constant repeats the name and literal `/proc/sys/kernel/osrelease` already declared at `tools/machinecost/machine.go:22`. `tools/` is a separate `main` package, so sharing it would mean exporting it from an internal package.

**Tool calls**
- Read `internal/peercli/doc.go` and grepped `cli.go` help text; my context lacked the package doc and most of the help.
- Grepped the repo for "Windows script", "peer approve" and "peer start"; my context had no repo-wide view of these messages.
- Scanned `docs/gate-farm.md` past line 440; only fragments of it were in context.
- Read `pair.go`, `pairings.go`, `peers.go`, the `wsl --shutdown` sites and `PATTERN-gate-farm`; none of these lines were in context.
