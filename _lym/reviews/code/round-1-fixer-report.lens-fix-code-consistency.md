```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the fix change set agrees with its surroundings and covers each finding's full set of sites.

Finding sets left unchecked: none. F15 and F14 I checked from context only, and F4 is excluded as decision-class.

1. **MEDIUM**: F1 change, twin doc left stale in the `lymnet/farmserve/doc.go` package doc.
   - It still says "The farm runs the stored release when it verifies against the pin and its lym is the server's own build."
   - `releaseStore.running()` now also reports none for a release whose plugin tar failed `checkStoredPlugin` at server start.

2. **MEDIUM**: F2 change, the `Options.Deploys` comment at `lymnet/farmlisten/run.go:91-92`.
   - It still says "A peer with none is pushed releases over its link, as is one whose login took no release."
   - Only a login that does not serve `release-install` now falls back (`errLoginServesNoInstall`); any other failed install deploys again.

3. **LOW**: F6 set, two siblings left naming the old forced command.
   - `lymnet/farmserve/modes.go:161`: "`lym farm entry <peer>` is the forced command of a peer's SSH login as the farm user."
   - `lymnet/peerengine/sshwords.go:5`: "FarmEntryMode is the farm mode word of the forced command a peer's key runs". Lines 1 and 8 there say the same of "the forced command".
   - The forced command is now the root-owned login, which hands those words to `farm entry`.

4. **LOW**: F3/F8 change, `lymnet/netdirs/netdirs.go:93`.
   - `DeployPendingName` is still "the record … of a release installed there whose check has not ended".
   - The record is now written before the install, marked `installing`, and also names the kept release during a swap back.

5. **LOW**: F2 change, comments that say a status line is posted only after a failed check.
   - The `Deploy.Report` field comment in `lymnet/farmlisten/deploy.go`: "posts a status line to the hub's orch once a check failed and the swap back ended".
   - `internal/gatecli/farmdeploy.go`, the `peerDeploy` comment: "A failed check after a deploy, with its swap back, is posted".
   - `recoverInstall` now also posts when an install fails and the kept release does not serve.

Tool calls:
1. Searched the repository for "forced command" (F5, F6): my context held only some of those sites.
2. Searched for the old link-fallback wording (F2): `run.go` was in context only as a pre-fix dump, and other files were unseen.
3. Searched for plugin-check and running-release claims (F1): docs and package docs outside what had been read.
4. Searched lock and deploy-record users (F3, F13): `netdirs.go` had not been read.
5. Read the `modes.go`, `sshwords.go`, `docs/gate-farm.md` and `farmserve/doc.go` passages: those spans were not in context.

I created no throwaway repositories.
