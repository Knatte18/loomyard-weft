```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the change set, run from context.

**MEDIUM: `recoverInstall` in `lymnet/farmlisten/deploy.go` can downgrade a farm that was serving fine.**
- It requires the farm to report the kept serial (`startAndCheck(link, kept, false)`), and swaps back otherwise.
- Kept is only the last release the farm ran while this machine held it (`keepServed`).
- Case: the farm runs release 35, installed by another machine, kept is 30 and this machine holds 40. The install of 40 fails before the server is stopped (SSH error, wrong key, missing `openssl`).
- `await(30)` never closes, because `running` is 35. `swapBack` then installs 30 over the healthy 35 and reports that 35's farm "did not serve".
- The same happens to a farm that runs no release (`ReleaseRunning` 0).

**LOW: the resume path for an unconfirmed install leaves the farm marked down.**
- Path: `resumeDeploy`, then `checkDeploy(..., installed=false)`, then a failed check and a swap back.
- The swapped-back server's Hello arrives while `link.busy` is set. `report` calls `deployRelease`, which marks the farm down with "takes this machine's release N … wait for it to connect again".
- No failed record is written and nothing closes the connection, so no further Hello or deploy comes and that cause stays.
- `recoverInstall` sets `installFailure` for this; the resume path sets nothing.

**LOW: after a transient install failure, "the farm's next connection deploys it again" may never happen.**
- If the login failed before stopping the server, the connection stays up and the check passes on the old Hello.
- `markPeerDown` then leaves the farm down with no Provision, and nothing forces a reconnect.

**LOW: the new `kept >= serial` guard in `deployRelease` sends the release over the link.**
- Case: deploy of N passed (kept is N), and the farm later reports a running release below N, for example after a restore of its previous binary.
- `report` now pushes N over the link through the farm's own `lym`. It never redeploys over SSH.

**LOW: `checkStoredPlugin` in `lymnet/farmserve/release.go` treats "could not unpack" the same as "wrong plugin".**
- Case: the temp directory is full or unusable at server start.
- A good release then reports as not running, the deploy check fails, and `failed.json` bans it. The swap back's start can fail the same way.

**LOW: `checkStoredPlugin` only checks a release that already counts as running at start.**
- If the pin is absent or differs at start, `running()` is false and the check is skipped.
- A later `take` or `repin` to the login's key then makes the same stored release count as running, unchecked. `dropUnverified` keeps it, since it verifies against the new key.

**LOW: variable name in the new stage of `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn`.**
- `unsigned, _ := buildOf(t, r3, "R50")` names the lym of release 50, which is then signed. The tampered part is the plugin tar, so the name misstates what the stage tests.

The new test stage does fail with the defect in place: the parent's red-check failed at `update_integration_linux_test.go:505`. I found no broken caller of the changed `lock`, `checkDeploy`, `writeRecord` or `SetupSSHD` signatures.

Tool calls: none, context was enough. I created no throwaway repository.
