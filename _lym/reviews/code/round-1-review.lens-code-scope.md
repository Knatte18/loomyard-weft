```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the Goal points of the decision record.

**Decisions** (the decision record alone is the answer key, and it has no `Added after Discussion` entries):
- **G1:** The farm login gets one path that runs no `lym`. It is a root-owned script that the peer setup script writes. It takes a binary on stdin from the paired caller's key, checks the signature, installs the binary beside the old one and swaps it in.
- **G2:** On a deploy, the caller copies its verified release over that path and starts the server. It then checks within a bounded time that the server starts, accepts the link and reports its release.
- **G3:** When the check fails, the caller copies back the kept previous release and starts it. It posts a status line to the hub's orch and pushes no release up to the failed one to that farm again.
- **G4:** The path takes only a release the trusted key signed and runs nothing else.
- **G5:** `docs/gate-farm.md` and `PATTERN-lym-release` describe the caller-driven update and the swap back.
- **T:** Extend `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` and `TestAProbedReleaseIsInstalled` with a release that fails the check and one that is unsigned.

**Changes and the decision each traces to:**
- **C1** `lymnet/peerengine/login.go` `LoginScript`; `setup.go` writes the login and points the forced command at it → G1, G4.
- **C2** `setup.go` `serverLockLines` extracted from `installServerScript` → forced by C1, since the login reuses the server lock.
- **C3** `peerengine.WriteReleasePayload`, `ReleaseInstallWord` → G2.
- **C4** `peerengine/dirs.go` `DeployDir`, the deploy names in `netdirs`, `lymdirs.DeployKeptDirName` → G2 and G3 (kept release, failed record). The `lymdirs` export is forced by the T test.
- **C5** `lymnet/farmlisten/deploy.go`, plus the hooks in `accept.go`, `run.go` and `update.go` → G2 and G3. The pending-check resume and the cross-hub lock are forced by G2 and G3 running in several listeners.
- **C6** `internal/gatecli/farmdeploy.go` and `farm.go` wiring → G2 and G3, with `Report` going through `orchcli.NotifyPrime`.
- **C7** `docs/gate-farm.md`, `pattern/PATTERN-lym-release.md` → G5. The `farmlisten/doc.go` and `peerengine/doc.go` edits are forced by C1 and C5.
- **C8** `internal/farmlive` test extensions → T. The `setup_integration_test.go` expectation change is forced by C1.

**Decisions and the changes that build them:**
- G1 → C1, C2.
- G2 → C3, C4, C5, C6, but only partly (finding 1).
- G3 → C4, C5, C6.
- G4 → C1, but only partly (finding 2).
- G5 → C7.
- T → C8.

**Findings:**

1. **MEDIUM, class `scope`.** Location: `lymnet/farmlisten/deploy.go:309-326` (`deployRelease`) and `:352-366` (`runDeploy`, the `unusable` branch). The diff adds a fallback that the Goal does not license: the release still goes over the link, through the farm's own `lym`, in two cases.
   - No release is kept yet, so `deployRelease` returns false when `keptSerial` finds nothing. That covers every farm's first release after setup.
   - Any failed login install, transient ones included, sets `link.unusable` for the whole life of the listener.

   G2 says the calling machine drives the update and that a deploy goes over the login path. The Aim says the farm's `lym` must never strand the farm. In both cases above the update again passes through the farm's `lym`, which is the path the Goal removes. Evidence: `update.go` `report`, the `if deploy != nil && h.deployRelease(...)` line followed by the `sendRelease` link push; `deploy.go` `deployRelease` (`if _, found := link.deploy.keptSerial(); !found { return false }`). The summary's design decisions state the fallback as the writer's own choice; no record entry asks for it.

2. **MEDIUM, class `scope`.** Location: `lymnet/peerengine/login.go`, in `LoginScript` (the `sha256sum` line, about diff line 756). G4 is only partly built.
   - The login checks the manifest's signature, its platform and `lym_sha256`.
   - It never checks the plugin tar against the manifest's `plugin_tree_hash`, and installs it into the release directory as it arrives.
   - So the path stores release content that the trusted key did not sign.

   The link-push path does make this check: `lymnet/farmserve/push.go:78` compares `TreeHash(files)` with `r.manifest.PluginTreeHash`. Evidence of the manifest field: `lymnet/lymrelease/manifest.go:31` (`PluginTreeHash`).

**Tool calls:** none.
