```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points and the two added entries (lens code-scope, read-only).

## List: changes to decisions

| # | Change | Traces to |
|---|---|---|
| C1 | Per-peer directories: `peerroot.go`, `ramroot.go`, tree, build and prebuilt stores, trim per peer, `lymdirs` peer names, pairings already per peer | G1 (D6, both modes) |
| C2 | `RunView` and binds, so a runner sees its own run and its peer's caches; tree path given as the view path | G2 |
| C3 | `prune.go`, called in `serve.go` | G3 |
| C4 | `EnterOwnUser`, `mapOwnUserIDs`, `MountOwnUser`, `farmownuser.go`, the `lymdirs` own-user names | G4, G5, exports |
| C5 | Identity choice, credential and gid mapping, home masks, `PATH`-only environment, `runIdentity.act`, `handOver` | G6 |
| C6 | Probe with subordinate id, home mask and RAM root; `ownUserNeeds` refusal | G7 |
| C7 | `ownrelease.go`, `ErrRestart`, exit 6 and re-exec, release store reading the machine's records | G8 |
| C8 | `farmserver.go`, `start.go`, `cli.go`, `doc.go` in `machinecli` | G4 |
| C9 | Own-user repin ignored, `takeOwn`, `trusted()` | Forced by C7: `lymrelease.Install` judges by the machine's own trust |
| C10 | Skip on EACCES for masks and remounts | Forced by C5: another uid cannot reach every host mount |
| C11 | `leaveSessionKeyring`, in both modes | G6 and D6's title ("never reaches the serving user's keys"). Farm-user mode gets it too through the one shared runner path |
| C12 | `fileID` in trim's in-use check | Forced by C2: a run's executable path differs from the server's |
| C13 | Prebuilt store one level down | Forced by C2: its lock must lie in a bound directory |
| C14 | Unapproved-peer refusal drops the setup script in own-user mode | Forced by C4 |
| C15 | Changed tests, `farmkit/peers.go`, `gatecli` integration tests | Forced by C1 and C2, or they test C1 to C8 |
| C16 | `docs/`, `farmserve/doc.go`, `pattern/` backgrounds | Forced by C1 to C8 |

No change traces to none.

## List: decisions to changes

| Goal point | Built by |
|---|---|
| G1: per-peer pairings, run trees and stores in both modes | C1 |
| G2: runner mounts only its run's tree and its peer's stores | C2 |
| G3: removal at start of each unapproved peer's directory | C3: pairings, RAM root directory and, in own-user mode, the caches |
| G4: server started by `lym machine start` while own-user serving is on, in its own mapped user namespace | C4, C8 |
| G5: tmpfs over `/srv`, RAM root in it, two state directories bind-mounted | C4 |
| G6: runners as subordinate ids, home masked | C5, C10, C11 |
| G7: start probe with D6's named checks | C6. All four named checks are in `ownUserNeeds` |
| G8: `lymrelease.Install` under `ReleaseInstallLockName`, restart once runs drain, Hello takes releases, Update frame refused | C7. The Hello's `Releases` and the Update refusal are existing code that both modes share (`dial.go:221`, `connection.go` `requestUpdate`), and its cause says a new lym comes only as a signed release |
| Exports: `lymdirs` own-user names, own-user start mode | C4, read by `farmserve` and `machinecli` |
| Added entry (arbiter): OSL46 settings unchecked, the probe decides | C6. No measurement of OSL46 was added |
| Added entry (parent): OSL46 gap accepted | Needs no change |

The summary's "Not included" point, that no command links an own-user server to a sender, matches the entry: it assigns the outbound SSH sessions to peer-ssh-entry-link. It is no gap.

## Findings

None. Every change traces to a goal point or is forced by one, and every goal point and added entry has its change or needs none.

## Tool calls

1. One grep over `internal/farmserve` and `internal/gatecli`: where the Hello sets `Releases`, which my context lacked because the earlier search looked for a struct literal, and whether the setup script makes other per-peer directories a revoke should cover. It showed none.

No throwaway repository was created.
