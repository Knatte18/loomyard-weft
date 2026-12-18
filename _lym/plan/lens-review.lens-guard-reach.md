```yaml
lens: guard-reach
outcome: reported
```

Review of the plan cards through the guard-reach lens.

1. **MEDIUM. Card 10, `runStart` units branch, and Card 8, `UserUnits.Keep`/`Start`.** The `Booted` guard does not cover the state where no user manager or user bus can be reached. The main D11 path still takes the units branch and fails there.
   - The Windows script's last step is `wsl.exe -d <distro> -u <user> -e <Dirs.Lym> peer start` (card 4). That process has no login session and no `XDG_RUNTIME_DIR`.
   - `systemctl --user daemon-reload`, `enable` and `start` cannot reach a user bus there, yet `Booted` (whether `/run/systemd/system` exists) reads true under WSL with systemd.
   - So `Keep` errors on the very run that ends the root step.
   - Card 8's `UserUnits` has `Dir`, `Booted` and `Run` only. Neither card names a check for the user manager, a fallback to the direct start, or the order "linger first, then reach the user bus".
   - Evidence: card 8 Intent, on the `Booted` field and `Keep`; card 10 Intent, "on a machine whose units read `Booted`, keeps … and starts each process through its unit"; card 4 Intent, the Windows script's last line.

2. **MEDIUM. Card 10, the "own-user server outside the unit" branch.** The guard as written also fires on a server the unit itself started. A second `lym peer start` then reports the wrong case.
   - `OwnUserServes` is a try-lock on the own-user install directory's server lock (card 8). The server the unit started holds that same lock.
   - On a second run after the unit started the server, `OwnUserServes` reads true. The branch then "keeps the unit enabled, does not start it and says so", naming a server outside the unit.
   - It should tell "the unit is active" apart from "a server outside the unit serves". `UserUnits.State`'s `ActiveState` is at hand, but the card never consults it in this branch.
   - Its test does not reach this: the harness's `ownUserServes` returns false by default, so the "second run changes nothing new" row never meets the state.
   - Evidence: card 10 Intent and its `TestPeerStart` rows; card 8 `OwnUserServes`.

3. **MEDIUM. Cards 10 and 12, the direct peer-service start.** No check stops the direct start from running while a peer service already runs, so a second start launches a second one.
   - On a machine without systemd, every `lym peer start` (card 10) and every `lym machine start` (card 12, when the record's `PeerService` is set and no unit is loaded) calls `farmserve.StartPeerService`.
   - Card 8 gives `StartPeerService` no lock and no single-instance check, and card 7's `RunPeerService` takes none either.
   - Repeated runs pile up peer-service processes. That contradicts D11's "Run again, it changes nothing that already holds".
   - Evidence: card 8 `StartPeerService` ("starts … detached … reaps it in the background"); card 12 `startPeerService`; card 7 `PeerService`, which has no lock field.

4. **LOW. Card 9, `LackingRootSteps`, the dpkg check.** On a farm-user machine with no dpkg status file, the check turns into an error that every verb carries.
   - `UserDirs` always sets `DpkgStatus` to `netdirs.FarmDpkgStatusFile`. The card's "empty checks no package" escape applies only to a hand-built `Dirs`.
   - On a farm-user machine off Debian (D11 allows farm-user off WSL), the file does not exist. The card does not say whether a read failure is an error or "lacking".
   - Card 10 calls `LackingRootSteps` from `runApprove`, `runKeepOff`, `runServe`, `runList` and `runStart`, so an error there fails all of them.
   - The only parser of that file today is `farmserve`'s `missingPackages` (`lymnet/farmserve/entry.go:171`), which returns an error on a read failure. `peerengine` is the network layer and cannot import `farmserve`.
   - Evidence: card 9 Intent ("`DpkgStatus`, which `UserDirs` sets…"; "when dpkg's status at `DpkgStatus` lacks one of the base packages").

5. **LOW. Card 12, the unit check in `startOwnUserServer` and `startPeerService`.** The cards do not say what happens when `State` fails rather than reading "not loaded".
   - The choice "through the unit when `d.units` reads it loaded, else the spawn seam" is not gated on `Booted`.
   - On a machine with no systemd, `State` runs `systemctl` and gets an error. The card does not say whether that error falls through to the direct start or fails the outcome.
   - Evidence: card 12 Intent.

6. **LOW. Card 10 with card 8, a start racing `OwnUserServes`.** A server starting while `OwnUserServes` briefly holds the lock finds it held and exits 3.
   - Exit 3 is `RunningExit`, and the server unit lists it under `RestartPreventExitStatus`, so the unit stays down until the next boot or `lym machine start`.
   - The window is narrow, but neither card bounds it.
   - Evidence: card 8, `OwnUserServes` ("a try-lock that it releases at once") and `OwnUserServerUnit`'s `RestartPreventExitStatus`; `lymnet/farmserve/modes.go` (`RunMode`'s doc: "Where an own-user server runs already it exits 3").

The other guards the cards add can be reached:
- card 1: `parkFreed`, the key-change branch, and the refusal when no port is free;
- card 3: the user check, the root refusal, and the missing-key refusal;
- card 4: the keys-mode check in the setup script, and the setup script's refusals;
- card 6: the forward's recheck end;
- card 7: the sync once the policy directory appears;
- card 9: the exception, and a recorded mode and `serve off` staying as they are;
- card 10: the tent refusal;
- card 11: the refusals for no recorded port and for another port.

I made no further tool calls.
