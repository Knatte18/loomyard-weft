# Card 10 — module-names

**Create:**
- `lymnet/netdirs#CredentialDirName`
- `lymnet/netdirs#ReleaseKeyFileName`
- `lymnet/netdirs#ReleaseDirName`
- `lymnet/netdirs#ReleaseManifestFileName`
- `lymnet/netdirs#ReleaseSignatureFileName`
- `lymnet/netdirs#ReleasePluginTarFileName`
- `lymnet/netdirs#ReleaseInstallLockName`
- `lymnet/netdirs#ReleasePinDirName`
- `lymnet/netdirs#ReleasePinFileName`
- `lymnet/netdirs#ReleaseRefusedFileName`
- `lymnet/netdirs#PeersDirName`
- `lymnet/netdirs#PeerRecordName`
- `lymnet/netdirs#PeerSetupScriptName`
- `lymnet/netdirs#PeerSetupAppliedName`
- `lymnet/netdirs#PeerKeyPrefix`
- `lymnet/netdirs#PeerForwardsDirName`
- `lymnet/netdirs#PeerPortFirst`
- `lymnet/netdirs#PeerPortLast`
- `lymnet/netdirs#FarmPolicyDir`
- `lymnet/netdirs#FarmPolicyFileName`
- `lymnet/netdirs#FarmStatusDir`
- `lymnet/netdirs#FarmInstallDir`
- `lymnet/netdirs#FarmUserName`
- `lymnet/netdirs#FarmServerLockName`
- `lymnet/netdirs#FarmServerPidName`
- `lymnet/netdirs#FarmServerName`

**Edit:**
- `internal/lymdirs#CredentialDirName`
- `internal/lymdirs#ReleaseDirName`
- `internal/lymdirs#ReleasePluginTarFileName`
- `internal/lymdirs#ReleaseInstallLockName`
- `internal/lymdirs#PeerPortFirst`
- `internal/lymdirs#PeerPortLast`
- `internal/lymdirs#FarmPolicyDir`
- `internal/lymdirs#FarmPolicyFileName`
- `internal/lymdirs#FarmStatusDir`
- `internal/lymdirs#FarmInstallDir`
- `internal/lymdirs#FarmUserName`
- `internal/lymdirs#FarmServerLockName`
- `internal/lymdirs#FarmServerPidName`
- `internal/lymdirs#FarmServerName`
- `internal/lymdirs/doc.go`
- `docs/overview.md`

**Intent:** Package `netdirs` declares the names the module keeps under the base directories lym hands in, each with the doc comment its constant carries in `internal/lymdirs` today.

The package is public, since lym's own packages use some of the same names.
Each of those lym names stays in `internal/lymdirs`, so it remains the one declarer lym code reads,
and its value becomes the module's constant, as in `const ReleaseDirName = netdirs.ReleaseDirName`.
One literal therefore serves both modules, and no test has to pin two copies.
The edited set is the names the packages being moved use that a package staying in lym uses too;
a search of `lymdirs.<name>` outside those packages gave it.
The other names keep their literal in `internal/lymdirs` until the last package that reads them there has moved.

The `internal/lymdirs` package doc drops the word that it imports nothing:
it says the package imports the module's names alone, which import nothing in turn, so no import cycle through it is possible.
The package's line in `docs/overview.md`'s tree says the same in place of "a zero-import leaf".

The values are unchanged and the compiler holds the aliases, so no test is added.

**ImpactSummary:** Fourteen lym constants take their unchanged value from the module; every caller reads them as before.
