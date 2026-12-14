# Card 7 — release-frames

**Create:**
- `plan:internal/farmwire#FrameReleaseOffer` -> `const FrameReleaseOffer FrameType = 18`
- `plan:internal/farmwire#FrameReleaseFetch` -> `const FrameReleaseFetch FrameType = 19`
- `plan:internal/farmwire#FrameReleaseChunk` -> `const FrameReleaseChunk FrameType = 20`
- `plan:internal/farmwire#ReleaseOffer` -> `type ReleaseOffer struct`
- `plan:internal/farmwire#ReleaseFetch` -> `type ReleaseFetch struct`
- `plan:internal/farmwire#ReleaseChunk` -> `type ReleaseChunk struct`
- `plan:internal/farmwire#ReleasePartLym` -> `const ReleasePartLym = "lym"`
- `plan:internal/farmwire#ReleasePartFarm` -> `const ReleasePartFarm = "lymfarm"`
- `plan:internal/farmwire#ReleasePartPlugin` -> `const ReleasePartPlugin = "plugin"`
- `plan:internal/farmwire#UpdateProbeBound` -> `const UpdateProbeBound = 2 * time.Minute`

**Edit:**
- `internal/farmwire#Hello`
- `internal/farmwire_test#TestDecodePairing`
- `internal/farmserve#updateProbeBound`
- `internal/farmwire/doc.go`

**Uses:**
- `internal/farmserve/doc.go`

**Intent:** Add the Hello's release serials and the offer, fetch and chunk frames to the farm protocol (D1, D6; the farm's side of them is farm-release-swap's).

- `Hello` appends three fields, which an earlier end ignores: `ReleaseRunning` (`release_running`) and `ReleasePending` (`release_pending`), the serials of the release the farm runs and of one it holds to run next, 0 for none,
  and `ReleaseRefused` (`release_refused`), the serials it refused; all `omitempty`.
- `FrameReleaseOffer` goes from farm to caller with a `ReleaseOffer`: the manifest bytes and the signature, as `lymrelease.Signed` carries them.
- `FrameReleaseFetch` goes from caller to farm with a `ReleaseFetch` naming the offered serial.
  The farm answers with `FrameReleaseChunk` frames, each a `ReleaseChunk` of a part (`ReleasePartLym`, `ReleasePartFarm`, `ReleasePartPlugin`), its offset, at most `MaxChunkBytes` of data and the part's last mark,
  every part in order from offset 0.
- The three frames carry no run id and, like the update frames, are frozen, so a farm of a later build offers a release to a listener of this build.
  An end that predates them drops them: `farmserve`'s and `farmlisten`'s control dispatch drop an unknown frame type, so `ProtocolVersion` stays 13.
- `UpdateProbeBound` is the bound on a probe of a binary an update or a release brings; `farmserve`'s `updateProbeBound` stays declared, now as `= farmwire.UpdateProbeBound`,
  so its one use in `updater.probe` reads it unchanged and the listener's install probe (D6) and the farm's update probe share one value.

`doc.go`'s Provisioning or Update section gains a Release section stating the frames, their direction, the parts and that they are frozen; the Frozen messages paragraph names the three messages.

`TestDecodePairing` already pins the frozen frame numbers and field names: its `FrameTypeValues` row adds 18, 19 and 20, and its `FieldNames` rows add the Hello's three fields and the three new messages,
and the test carries `//lym:seam` lines for `ReleaseOffer`, `ReleaseFetch` and `ReleaseChunk`.
The rows add no measurable time to a tier0 run.

**ImpactSummary:** Additive wire change: three new frozen frames and three appended Hello fields; farmserve's probe bound now reads the shared constant with the same value, so neither end's behaviour changes.
