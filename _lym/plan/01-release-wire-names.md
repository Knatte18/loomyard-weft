# Card 1 — release-wire-names

**Create:**
- `plan:internal/farmwire#FrameReleaseHeld` -> `const FrameReleaseHeld FrameType = 21`
- `plan:internal/farmwire#FrameReleasePush` -> `const FrameReleasePush FrameType = 22`
- `plan:internal/farmwire#FrameReleasePushChunk` -> `const FrameReleasePushChunk FrameType = 23`
- `plan:internal/farmwire#FrameRepin` -> `const FrameRepin FrameType = 24`
- `plan:internal/farmwire#ReleaseHeld` -> `type ReleaseHeld struct`
- `plan:internal/farmwire#ReleasePush` -> `type ReleasePush struct`
- `plan:internal/farmwire#Repin` -> `type Repin struct`
- `plan:internal/farmwire#ReleaseRefusal` -> `type ReleaseRefusal struct`
- `plan:internal/farmwire#RefuseReleaseMode` -> `const RefuseReleaseMode = "refuse-release"`
- `plan:internal/farmwire#RefusePreviousFlag` -> `const RefusePreviousFlag = "-previous"`
- `plan:internal/lymdirs#FarmPreviousReleaseDirName` -> `const FarmPreviousReleaseDirName = "lym-release.previous"`
- `plan:internal/lymdirs#FarmRepinMarkName` -> `const FarmRepinMarkName = "repin"`

**Extends:**
- `internal/farmwire#Hello`

**Edit:**
- `internal/farmwire/doc.go`
- `internal/farmwire_test#TestDecodePairing`

**Uses:**
- `internal/lymdirs/doc.go`
- `internal/farmwire#ReleaseChunk`
- `internal/farmwire#UpdateChunk`

**Intent:**
Name every frame, message, field and path the farm's release swap needs, so the later cards share one wire vocabulary and one set of file names.

Frames, each carrying no run id, values fixed on the wire:
- `FrameReleaseHeld` (21), caller to farm: a `ReleaseHeld` the listener sends once after a releases-aware farm's Hello.
  `ReleaseHeld` holds `Machine string` (`json:"machine"`), the listener machine's name;
  `PublicKey string` (`json:"public_key"`), its trusted release key as `lymrelease.EncodeKey` renders it, empty for a machine that is not linked;
  and `Serial uint64` (`json:"serial"`), the serial of the verified release the machine holds, 0 for none.
- `FrameReleasePush` (22), caller to farm: a `ReleasePush` holding `Manifest []byte` and `Signature []byte` (`json:"manifest"`, `json:"signature"`), the whole signed release the listener sends.
  The plugin tar follows in `FrameReleasePushChunk` frames, each a `ReleaseChunk` of part `ReleasePartPlugin`, in order from offset 0 with its last chunk marked;
  `lym` then follows as `UpdateChunk` frames in `FrameUpdateChunk`, so the farm's existing receive takes it.
  A push of a release whose `lym` is the build the farm's Hello names (D5's migration) sends no `lym` chunks: the farm already runs that `lym`.
- `FrameReleasePushChunk` (23), caller to farm: one plugin-tar piece of a push, as above.
- `FrameRepin` (24), caller to farm: a `Repin` holding `Machine string` and `PublicKey string` (`json:"machine"`, `json:"public_key"`, the key encoded as in `ReleaseHeld`).
  The same kind value also marks the repin request a start sends to the listener's unix socket in a `SocketMessage` (card 7), and the listener's answer in a `SocketMessage` of the same kind carrying a `LeaseAnswer` whose `Refusal` is empty once the repin is taken; `SocketMessage` itself is unchanged.

`ReleaseRefusal` holds `Serial uint64`, `Build string` and `Cause string` (`json:"serial"`, `json:"build"`, `json:"cause"`): one release the farm refused, its `lym` build and why.

`Hello` gains appended fields, which an earlier end ignores:
- `Releases bool` (`json:"releases,omitempty"`): the farm takes releases, so the caller reports its release and never sends an `UpdateRequest`. A farm of a build before this change leaves it false, which is how a listener tells the old farm of D5's migration.
- `ReleasePin string` and `ReleasePinMachine string` (`json:"release_pin,omitempty"`, `json:"release_pin_machine,omitempty"`): the farm's pinned key, encoded as above, and the machine it was pinned from; empty while it holds no pin.
- `ReleaseRefusals []ReleaseRefusal` (`json:"release_refusals,omitempty"`): each refused release whose serial is above the running one, with its cause, so a listener holding one names the cause in its down reason (D4).
  `ReleaseRefused` keeps its meaning, the serials alone.

`RefuseReleaseMode` sits beside `ProbeMode` in `internal/farmwire/pairing.go`: the farm mode a start script runs as `<server> farm refuse-release [-previous] <cause>` (card 6), frozen as the other modes a start script relies on.
`RefusePreviousFlag` (`-previous`) sits beside it, frozen with it: the flag that makes the refused release's previous release the stored one.

`lymdirs` gains, beside `FarmPreviousServerName`:
- `FarmPreviousReleaseDirName`: the directory in the farm's install directory that keeps the record of the release whose `lym` `lymfarm.previous` holds.
- `FarmRepinMarkName`: the mark in a hub's farm directory that a `lym gate farm start --repin` leaves for the listener (cards 2 and 7).
The farm's pin and its stored release reuse `lymrelease.Dirs{State: <install dir>}`, so `ReleaseDirName`, `ReleasePinDirName`, `ReleasePinFileName`, `ReleaseManifestFileName`, `ReleaseSignatureFileName` and `ReleasePluginTarFileName` name them under the install directory (PATTERN-lym-files).
The farm's install lock is `ReleaseInstallLockName` in the install directory itself, beside the release directory and never inside it.

`internal/farmwire/doc.go`: the `# Release` section gains the held report, the push with its frame order, the repin frame and the Hello's `Releases`, pin and refusal fields;
the `# Update` section says a farm of this build refuses every `UpdateRequest`, which only a farm whose Hello lacks `Releases` still takes;
the frozen-start-script paragraph names the refuse-release mode.

Test, tier0: `TestDecodePairing` gains `//lym:seam` markers for `ReleaseHeld`, `ReleasePush`, `Repin` and `ReleaseRefusal`.
Its field-name rows gain those four types and `Hello`'s appended names, and its frame-number rows gain the four frame values.
Its `StartScriptContract` subtest pins `RefuseReleaseMode` and `RefusePreviousFlag` beside the modes it pins today.
It adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** additions only: four frame values, four messages, appended Hello fields, two lymdirs names, one mode constant and its flag, with no caller changed; `TestDecodePairing` pins the new shapes.

**Commit:** 1: Name the release push, held report and repin frames
