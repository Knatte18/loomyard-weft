```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens. For each decision, I traced the code paths that already write or read the state it changes.

**Paths traced, per decision:**
- **D8/D9, revision bumps.** `Approve` (`record.go:181-186`), `Revoke` (`record.go:331-334`), `SetKeptOff` (`record.go:395`), `SetServing` (`record.go:427`) and `storeSetupDestination` (`setup.go:73`) each run `Setup++` and rewrite the setup script. All of them conflict with D9's rule that the revision rises only for a root-step change. Approve, revoke, keep-off and serve are named in D9 and are Plan's call sites. `storeSetupDestination` is not named, and it **breaks** (F-B below).
- **D8/D9, parked ports.** `withRevokedPorts` stamps each entry with `record.Setup`. `dropAppliedRevokes` (`setup.go:83-99`) compares that stamp with the old applied file at `appliedPath()` (`dirs.go:70`, `setup-applied`), and `lowestFreePort` reads `Revoked`. This **breaks** (F-A below).
- **D8, policy read.** `ReadPolicy`/`Accepts` (`policy.go:55-77`) serve the farm-user server and `pruneRevokedPeers` (`serve.go:282`). A new `PublicKey` field decodes tolerantly. **Survives.**
- **D8, policy write.** `writePolicy` (`policy.go:92-119`) already writes into an operator-owned `FarmPolicyDir` once the directory exists, and returns `PolicyAwaitsSetup` while it does not. This matches D8's premise. **Survives.**
- **D9, root step.** `renderSetupScript` (`setup.go:243-310`) creates the policy directory as the operator and runs the farm user's install through `runuser`. Root executes no file the farm user can write today. **Survives.**
- **D9, Windows script.** In `farmssh.go:240-280`, root steps run `wsl -u root` with no farm-user file executed, and the watch window runs as the farm user. With the new script and task names, **survives**.
- **D10, own-user restart.** In `cmd/lym/farmownuser.go:58-61`, the outer starter `syscall.Exec`s the installed lym when it sees `farmExitRestart`, so the PID is kept. A second own-user start exits with `RunningExit` before `handOff` (`serve.go:245-248`). **Survives.**
- **D10, drain.** `answerHandoff` drains only for a handed pairing, and an own-user start never sends one (`serve.go:245`). D14 removes the slot drain. **Survives.**
- **D12/D13, keys.** `ensurePeerKey` is called from `MakeOffer` (`offer.go:85`) and `Approve` (`record.go:172`), keyed by peer name. D12's mark is cleared by both paths. **Survives.**
- **D14, slots.** `handOff` sends `opts.NamedSlots` and `answerHandoff` drains on more slots. D14 removes both. **Survives.**

**Findings:**

- **F-A — MEDIUM, design, `_lym/discussion/decision-record.md:197-202` (D8, with D9 at :230-231).** The parked-port rule rests on a revision that D9 stops raising, compared against a file that D9 stops writing.
  - **Revoke after upgrade.** `Revoke` and the hub-drop branch of `Approve` stamp a revoked entry with `next.Setup` after a `Setup++`. `dropAppliedRevokes` frees an entry once the old `setup-applied` file holds a value at or above that stamp. Once a revoke no longer raises `Setup` (D9), the entry carries the current revision. The applied file may already hold that revision, so the ports are freed at once on a machine whose root step predates D8. Its old `authorized_keys` still lets the revoked key listen on those ports. This is the case D8 says stays "parked as today", and the D8/D9 tier1 criterion at :502-504 expects the opposite.
  - **Entries parked before the new root step.** D9 records the new revision "under a new file name". `dropAppliedRevokes` still reads only `appliedPath()`, and the old root step writes nothing more to that file. So these entries are never freed, although D8 says the new root step "empties the file and frees them".
  - **Fix.** In D8, state what a revoked entry is stamped with once revisions stop rising: the revision of the root step that installs the drop-in. State which applied file `dropAppliedRevokes` compares against: the new one, or the new root step also writing the old one.
  - **Evidence:** `internal/peerengine/setup.go:83-99`, `internal/peerengine/record.go:181-186`, `internal/peerengine/record.go:331-334`, `internal/peerengine/dirs.go:69-71`.

- **F-B — MEDIUM, design, `_lym/discussion/decision-record.md:293-297` (D11, with D12 at :324-325 and D9 at :230-233).** `lym peer offer --ssh` remains a second writer of the SSH destination and port, and it raises the revision. The record is silent about this path.
  - On a farm-user machine, `MakeOffer` calls `storeSetupDestination`. That function refuses any login user other than the farm user, overwrites `record.SSH` (from which `SetupPort` reads the port), runs `Setup++` and rewrites the setup script.
  - D12 tells the WSL operator to pass `--ssh` to give the host. So a host-only change raises the revision, against D9's rule that it rises only for a root-step change.
  - A `--ssh` port that differs from the one D11 recorded silently replaces that port. D11 names `--ssh-port`, or the record, as the port's only source.
  - **Fix.** In D11/D12, state that `lym peer offer --ssh` sets only the token's host, never the recorded port or the revision. Alternatively, route its port through D11's recording, so a changed port takes D9's rerun rule.
  - **Evidence:** `internal/peerengine/offer.go:81-84`, `internal/peerengine/setup.go:58-79`.

**Tool calls:**
1. Read `record.go` 150-200 and 300-440, and grepped `Revoked` users. My context lacked the revision bumps and parking in the approve, revoke, keep-off and serve verbs.
2. Grepped readers of `appliedPath`, `Setup` and `storeSetupDestination`. I needed every path that reads the revision or the applied file.
3. Read `offer.go` 55-100. My context lacked `MakeOffer`'s call to `storeSetupDestination`.

I created no throwaway repositories.
