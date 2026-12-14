# Card 9 — listener-release

**Create:**
- `plan:internal/farmlisten#ReplaceListenerVerb` -> `const ReplaceListenerVerb = "replace-listener"`
- `plan:internal/farmlisten#ReleaseFetchBound` -> `const ReleaseFetchBound = 10 * time.Minute`
- `plan:internal/farmlisten#hub.offer` -> `func (h *hub) offer(held *heldFarm, body []byte)`
- `plan:internal/farmlisten#hub.receiveChunk` -> `func (h *hub) receiveChunk(held *heldFarm, body []byte)`
- `plan:internal/farmlisten_test#TestAnOfferedReleaseIsInstalled` -> `func TestAnOfferedReleaseIsInstalled(t *testing.T)`

**Edit:**
- `internal/farmlisten#Options`
- `internal/farmlisten#Run`
- `internal/farmlisten#State`
- `internal/farmlisten#State.DownReason`
- `internal/farmlisten#Farm`
- `internal/farmlisten#hub`
- `internal/farmlisten#heldFarm`
- `internal/farmlisten#hub.control`
- `internal/farmlisten#hub.greet`
- `internal/farmlisten#hub.drainWhen`
- `internal/farmlisten_test#greetAs` -> `func greetAs(t *testing.T, address string, hello farmwire.Hello) *farmwire.Conn`
- `internal/farmlisten_test#TestAFarmIsSentTheFarmServerBinaryBesideLymWhenItsBuildDiffers`
- `internal/farmlisten_test#TestDownReason`

**Extends:**
- `internal/farmlisten/doc.go`

**Uses:**
- `internal/farmlisten_test#waitState`
- `internal/lymrelease#Decide`
- `internal/lymrelease#Install`
- `internal/farmwire#ReleaseOffer`
- `internal/farmwire#ReleaseChunk`

**Intent:** Make the listener record the farm's Hello serials and its own binary identity, and install a verified release the farm offers (D1, D6, D7).

- `Farm` gains `ReleaseSerials []uint64` (`release_serials,omitempty`): the running, pending and refused serials the Hello names, which `greet` copies; a farm whose Hello names none records none and still counts as connected.
- `Farm` also gains `ReleaseDown` (`release_down,omitempty`), the cause of a dev or refused verdict.
  It is a field of its own because `control` rewrites `Down` from every `FrameProvisionState` and `update` writes its build cause there;
  neither touches `ReleaseDown`, so a later ready ProvisionState never clears the release's cause.
  `State.DownReason` names `ReleaseDown` ahead of `Down`, so a farm with a release cause takes no run of the hub, and its gate runs stay on this machine until a newer signed deploy passes the probe.
- `State` gains `BinarySHA256` (`binary_sha256,omitempty`), the SHA-256 of the `lym` binary the listener runs, which `Run` writes from `Options.BinarySHA256` at start; a record without it counts as another binary.
- `Options` gains `BinarySHA256`; `Release *lymrelease.Machine`, nil to ignore every offer;
  `RecordEvent func(what string)`, nil to record none;
  and `ReleaseFetchBound`, the longest a fetch may take from its request to its last chunk, `ReleaseFetchBound` when zero, which tests shorten.
- `control` hands a `FrameReleaseOffer` to `offer` and a `FrameReleaseChunk` to `receiveChunk`, each aside from the mux's reader so the connection keeps reading.
  `offer` decodes the offer and runs `lymrelease.Decide`:
  no install and current log and record nothing; dev and refused set the farm's `ReleaseDown` to the verdict's cause, which names the way forward, and write the record;
  install sends a `FrameReleaseFetch` and spools the chunks `receiveChunk` takes into `lymtemp` files, one per part.
  A chunk of an unknown part, or whose offset is not the part's spooled length, abandons the spool with a warning.
  So does a fetch whose last chunk has not arrived within the fetch bound, or a dropped connection.
  An abandoned spool is removed, nothing is installed, and the farm's next offer, at its next connection, fetches again.
  An offer while a fetch or install is under way is dropped.
  Once every part is whole, `offer` runs `lymrelease.Install`.
  A `*ProbeError` sets `ReleaseDown` to the cause and the way forward, a newer signed deploy whose `lym` passes the probe on this machine, until which its gate runs stay on this machine, and calls `RecordEvent`.
  Any other install error is logged as a warning and marks nothing down: `Holds` stays false, so the farm's next offer installs again.
- `hub` counts an `Install` call under way, never a fetch, so a stalled fetch never holds the listener up.
  `drainWhen` waits for that count to reach zero before it calls stop, and `Run` waits for it before it returns on any end, a cancelled context and a given-up forward included,
  so the listener ends only once the install lock is released.
  After a successful install the replaced `lym` drains the listener through its existing binary watch.
- `ReplaceListenerVerb` names the replacing start's verb under `lym gate farm`, which `tools/deploy` and `gatecli` both spell through it.
- `greetAs` takes the whole `Hello` it sends; `TestAFarmIsSentTheFarmServerBinaryBesideLymWhenItsBuildDiffers` passes its build in one.
  The update path is unchanged: the listener still sends its `lymfarm` until farm-release-swap lands, as the record's Goal states.
  D6's rule that a dev-stamped listener does not push belongs to the push that replaces the update path in farm-release-swap; this card leaves today's update path as it is.

The listener runs outside every tent, so it can write the install directory and the plugin cache; `Options.Release` is what bounds what an offer can change, and only a release signed by the machine's trusted key passes `Decide`.
`doc.go` gains a Release section: the recorded serials and binary identity, the offer, fetch and install, the fetch bound, the release down cause and the wait for an install at the listener's end.

`TestAnOfferedReleaseIsInstalled`, tier0, starts a listener with `startOnFreePort` and a `Release` machine in `t.TempDir()` with a fake probe and a pin of a test key, and plays the farm through `greetAs`, with rows:
the Hello's serials and the listener's binary identity land in the state record;
a verified offer is fetched and installed, leaving the machine's `lym` and `lymfarm` with the release's bytes;
a dev-stamped machine fetches nothing and its down reason names the dev build, and still does after the farm sends a ready ProvisionState;
a failed probe keeps the old `lym`, records the refused serial, calls `RecordEvent` and its down reason names a newer signed deploy;
an offer signed by another key fetches nothing and marks nothing down;
a fetch whose chunks stop is abandoned once a shortened fetch bound passes, and a later offer on a new connection is fetched.
`TestDownReason` gains a row: a farm whose `ReleaseDown` is set and whose `Down` is empty takes no run, its reason naming the release cause.
They add about two seconds to a tier0 run.

**ImpactSummary:** Additive within farmlisten: new record fields and options default to today's behaviour; DownReason gains one case ahead of Down; the one re-signed test helper has three callers in one test, all listed.
