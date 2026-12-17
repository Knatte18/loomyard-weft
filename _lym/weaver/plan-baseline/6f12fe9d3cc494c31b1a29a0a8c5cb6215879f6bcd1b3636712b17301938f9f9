# Card 10 — module-names

**Create:**
- `plan:lymnet/netdirs#CredentialDirName` -> `const CredentialDirName = "lym-credentials"`
- `plan:lymnet/netdirs#ReleaseKeyFileName` -> `const ReleaseKeyFileName = "release-key"`
- `plan:lymnet/netdirs#ReleaseDirName` -> `const ReleaseDirName = "lym-release"`
- `plan:lymnet/netdirs#ReleaseManifestFileName` -> `const ReleaseManifestFileName = "manifest.json"`
- `plan:lymnet/netdirs#ReleaseSignatureFileName` -> `const ReleaseSignatureFileName = "manifest.sig"`
- `plan:lymnet/netdirs#ReleasePluginTarFileName` -> `const ReleasePluginTarFileName = "plugin.tar"`
- `plan:lymnet/netdirs#ReleaseInstallLockName` -> `const ReleaseInstallLockName = "install.lock"`
- `plan:lymnet/netdirs#ReleasePinDirName` -> `const ReleasePinDirName = "lym-release-pin"`
- `plan:lymnet/netdirs#ReleasePinFileName` -> `const ReleasePinFileName = "pin.json"`
- `plan:lymnet/netdirs#ReleaseRefusedFileName` -> `const ReleaseRefusedFileName = "refused.json"`
- `plan:lymnet/netdirs#PeersDirName` -> `const PeersDirName = "peers"`
- `plan:lymnet/netdirs#PeerRecordName` -> `const PeerRecordName = "peers.json"`
- `plan:lymnet/netdirs#PeerSetupScriptName` -> `const PeerSetupScriptName = "peer-setup.sh"`
- `plan:lymnet/netdirs#PeerSetupAppliedName` -> `const PeerSetupAppliedName = "setup-applied"`
- `plan:lymnet/netdirs#PeerKeyPrefix` -> `const PeerKeyPrefix = "peer-"`
- `plan:lymnet/netdirs#PeerForwardsDirName` -> `const PeerForwardsDirName = "forwards"`
- `plan:lymnet/netdirs#PeerPortFirst` -> `const PeerPortFirst = 42100`
- `plan:lymnet/netdirs#PeerPortLast` -> `const PeerPortLast = 42999`
- `plan:lymnet/netdirs#FarmPolicyDir` -> `const FarmPolicyDir = "/var/lib/lymfarm-policy"`
- `plan:lymnet/netdirs#FarmPolicyFileName` -> `const FarmPolicyFileName = "policy.json"`
- `plan:lymnet/netdirs#FarmStatusDir` -> `const FarmStatusDir = "/var/lib/lymfarm-status"`
- `plan:lymnet/netdirs#FarmInstallDir` -> `const FarmInstallDir = "/var/lib/lymfarm"`
- `plan:lymnet/netdirs#FarmUserName` -> `const FarmUserName = "lymfarm"`
- `plan:lymnet/netdirs#FarmServerLockName` -> `const FarmServerLockName = "lymfarm.lock"`
- `plan:lymnet/netdirs#FarmServerPidName` -> `const FarmServerPidName = "lymfarm.pid"`
- `plan:lymnet/netdirs#FarmServerName` -> `const FarmServerName = "lym"`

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
