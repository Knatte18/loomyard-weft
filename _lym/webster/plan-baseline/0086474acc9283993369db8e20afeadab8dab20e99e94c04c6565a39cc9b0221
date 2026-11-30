# Card 1 — lymdirs-farm-paths

**Create:**
- `internal/lymdirs#FarmDirName`
- `internal/lymdirs#FarmTokenFileName`
- `internal/lymdirs#FarmServerBinDirName`
- `internal/lymdirs#FarmListenerStateName`
- `internal/lymdirs#FarmListenerLockName`
- `internal/lymdirs#FarmListenerLogName`
- `internal/lymdirs#FarmListenerSocketName`
- `internal/lymdirs#FarmInstallDir`
- `internal/lymdirs#FarmServerLockName`
- `internal/lymdirs#FarmServerPidName`
- `internal/lymdirs#FarmHandoffSocketName`
- `internal/lymdirs#FarmPairingsDirName`
- `internal/lymdirs#FarmStartScriptPrefix`
- `internal/lymdirs#FarmRAMRootDir`
- `internal/lymdirs#FarmGoDirName`

**Extends:**
- `internal/lymdirs/doc.go`

**Intent:** Name every farm path the Constraints list in `internal/lymdirs`, so no other package spells one (`PATTERN-lym-files`).
On the caller, `FarmDirName` is the directory under the hub's board-level `.lym` (`fabriclayout.HubScratchDir`).
It holds the hub's farm token (`FarmTokenFileName`, a per-machine file, mode 0600, D2),
the kept `lymfarm` binaries named by their SHA-256 (`FarmServerBinDirName`),
and the listener's state record, lock, log and socket (`FarmListener*`).
On the farm, `FarmInstallDir` is the absolute install directory inside WSL2.
It holds the installed server, its exclusive lock (`FarmServerLockName`), the pid file the lock's holder writes (`FarmServerPidName`), the handoff socket, the stored pairings (`FarmPairingsDirName`) and each hub's start script (`FarmStartScriptPrefix` plus the hub's short name).
`FarmRAMRootDir` and `FarmGoDirName` name the RAM root and the Go directory, which farm-tier-run's runner uses; they are declared here because the Constraints place every farm path in this part.
Each constant's doc comment says where its directory or file sits, which machine holds it and what it holds; the package doc names the farm group beside the other hub-level names.
The constants are values only, so no test covers them; the cards that read them test the files they name.

**ImpactSummary:** Adds constants to a leaf package; nothing reads them yet, so no caller changes.
