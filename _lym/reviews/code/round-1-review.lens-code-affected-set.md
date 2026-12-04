```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set lens: what the diff's changes force outside the lines it touches.

Per change, the set found:

1. **farmserve's run-user and dpkg constants moved to `lymdirs`** (`FarmRunUserName`, `FarmRunUserHome`, `FarmRunUserShell`, `FarmDpkgStatusFile`).
   - Set: `farmserve/launch_linux.go` (ensureRunUser, createRunUser), `serve.go:171`, `provision_integration_linux_test.go:85-94`, `lymdirs/doc.go`, and the research docs that quote `lymfarm-run`.
   - Covered. A grep for `runUserName|runUserHome|runUserShell|dpkgStatusFile` in Go code finds nothing left.
   - The research docs (`docs/research/gate/septim-farm-*.md`, `farm-tmux-rest-*.md`) are measurement reports that name the account by its value, so the move doesn't touch them.
2. **New `lymbin.StartRootFarm`, and `endFarmOnCleanup` split out of `StartFarm`.**
   - Set: every `lymbin.StartFarm` caller in farmserve, farmlisten and gatecli (the signature and behaviour are unchanged), the `lymbin` package doc, the PATTERN.md one-liner, and `pattern/PATTERN-test-isolation.md:190-199`.
   - Covered. Both rule texts now name `lymbin.StartRootFarm` as the root-mode start.
   - No scan test enumerates lymbin's allowed programs, so no test fixture needed updating.
3. **lymbin's os/exec exemption widened to `newuidmap` and `newgidmap`.**
   - Set: `pattern/PATTERN-test-isolation.md:191-194` and `lymbin.go:4-8`.
   - Covered, with matching wording, and it does what the Goal's fourth point asks.
   - Gap: `StartRootFarm` also execs `/bin/sh` running lymbin's own two-stage script, which runs `mount -t tmpfs` and `mount --bind` (farm_linux.go:344-368, 416). Neither rule text names that shell. Both bound the exemption to "a built `lymfarm` or its start script", and "its start script" there means the farm's own start program, not a lymbin-authored wrapper. See finding 1.
4. **`lymbin.go` doc changed from "Tier1 test files alone call the farm functions" to "tier 1 and above".**
   - Set: callers at tier 1 (farmserve, farmlisten) and at tier 2 (the gatecli umask tests).
   - Covered. The new text matches the existing tier-2 callers.
5. **`farmRig.startServer` split into `serverInput`.**
   - Set: `startFarm`, `reconnect` and the new `startRootFarm`.
   - Covered, behaviour unchanged.
6. **Umask test doc lost its "no tier can start such a farm" sentences.**
   - Set: any other text claiming root mode can't be tested.
   - A grep for "No tier can", "needs real root", "no second uid" and "maps that one uid" finds no stale copy. Covered.
7. **Commit messages and declared PATTERN changes.**
   - This round's directive renders no declared-changes list, so nothing is owed under "Declared PATTERN changes landed".
   - No trailer is required: no PATTERN rule is departed from, no check is loosened (the umask test's assertions are unchanged; only doc lines were removed), and this is not a bug fix.
   - Commit 4af43f21's body says "The .NET umask 077 test now runs through that server". Commit f5b910ca then keeps the old test and adds a new one, so that sentence is stale history in the log. It is not a trailer issue, so I raise no finding.

Findings:

1. **LOW · consistency** · `pattern/PATTERN-test-isolation.md:191-196`, `internal/testkit/lymbin/lymbin.go:4-8`
   - Summary: the widened os/exec exemption names `newuidmap`/`newgidmap` but not the lymbin-owned `/bin/sh` stage that `StartRootFarm` spawns to run `mount` commands before the server.
   - Fix: add that shell stage to the bound in both texts, e.g. "and the shell stage that mounts the root-mode farm's tmpfs and passwd bind in that namespace".
   - Evidence: `internal/testkit/lymbin/farm_linux.go:344-368` (rootFarmWaitScript and rootFarmMountScript) and `:416` (`exec.Command(shellPath, args...)`).

No other member of the affected set is left wrong.

Tool calls:
- grep across `.md`, `.go` and `.yaml` for StartFarm, the "farm functions" doc line, newuidmap/subuid, the moved constants' values, and `StartFarm` callers outside the manifest. The manifest held no repo-wide doc or caller search.
- grep for a scan test that bounds lymbin's exec programs, and for lymbin's exec sites, to learn whether a pattern test enumerates the exemption. The manifest didn't show one.
- grep for stale "root mode is untestable" claims and for farmserve/farmkit docs naming the start path, which the manifest lacked.

I created no throwaway repositories.
