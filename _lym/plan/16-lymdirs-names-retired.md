# Card 16 — lymdirs-names-retired

**Delete:**
- `internal/lymdirs#ReleaseKeyFileName`
- `internal/lymdirs#ReleaseManifestFileName`
- `internal/lymdirs#ReleaseSignatureFileName`
- `internal/lymdirs#ReleasePinDirName`
- `internal/lymdirs#ReleasePinFileName`
- `internal/lymdirs#ReleaseRefusedFileName`
- `internal/lymdirs#PeersDirName`
- `internal/lymdirs#PeerRecordName`
- `internal/lymdirs#PeerSetupScriptName`
- `internal/lymdirs#PeerSetupAppliedName`
- `internal/lymdirs#PeerKeyPrefix`
- `internal/lymdirs#PeerForwardsDirName`

**Edit:**
- `internal/lymdirs/doc.go`
- `pattern/PATTERN-lym-files.md`

**After:**
- `14-lymrelease-move`
- `15-peerengine-move`

**Intent:** Remove the names only the moved packages read from `internal/lymdirs`, so each has one declaration, in `lymnet/netdirs`.

The package doc drops its lines on them and says `lymnet/netdirs` names what the module keeps under the directories lym hands it.
The "Machine-wide state" section of `pattern/PATTERN-lym-files.md` names the release, pin, credential and peers entries by the `netdirs` constants,
and states that `lymdirs` takes the names both modules use from there.
The values are unchanged and the build proves no caller is left, so no test is added.

**ImpactSummary:** No caller remains in lym; the compiler is the check.
