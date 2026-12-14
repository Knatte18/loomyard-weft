# Card 9 — listener-release

**Create:**
- `plan:internal/farmlisten#ReplaceListenerVerb` -> `const ReplaceListenerVerb = "replace-listener"`
- `plan:internal/farmlisten#ReleaseFetchBound` -> `const ReleaseFetchBound = 10 * time.Minute`
- `plan:internal/farmlisten#hub.offer` -> `func (h *hub) offer(held *heldFarm, body []byte)`
- `plan:internal/farmlisten#hub.receiveChunk` -> `func (h *hub) receiveChunk(held *heldFarm, body []byte)`
- `plan:internal/farmlisten_test#TestAReleaseOfferShortOfTheProbeInstallsNothing` -> `func TestAReleaseOfferShortOfTheProbeInstallsNothing(t *testing.T)`
- `plan:internal/farmlisten_test#TestAProbedReleaseIsInstalled` -> `func TestAProbedReleaseIsInstalled(t *testing.T)`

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
- `internal/farmlisten#hub.newRelay`
- `internal/farmlisten#hub.drainWhen`
- `internal/farmlisten_test#greetAs` -> `func greetAs(t *testing.T, address string, hello farmwire.Hello) *farmwire.Conn`
- `internal/farmlisten_test#TestAFarmIsSentTheFarmServerBinaryBesideLymWhenItsBuildDiffers`
- `internal/farmlisten_test#TestDownReason`
- `internal/farmlisten/doc.go`
- `internal/gatecli/farmdoc.go`

**Uses:**
- `internal/farmlisten_test#waitState`
- `internal/lymrelease#Decide`
- `internal/lymrelease#Install`
- `internal/lymrelease#Trusted`
- `internal/lymrelease#ReadRefused`
- `internal/lymrelease#RunProbe`
- `internal/farmwire#ReleaseOffer`
- `internal/farmwire#ReleaseChunk`

**Intent:** Make the listener record the farm's Hello serials and its own binary identity, and install a verified release the farm offers (D1, D6, D7).

- `Farm` gains `ReleaseSerials []uint64` (`release_serials,omitempty`): the running, pending and refused serials the Hello names, which `greet` copies; a farm whose Hello names none records none and still counts as connected.
- `Farm` also gains `ReleaseDown` (`release_down,omitempty`), the cause of a dev or refused verdict with its way forward.
  It is a field of its own because `control` rewrites `Down` from every `FrameProvisionState` and `update` writes its build cause there;
  neither touches `ReleaseDown`, so a later ready ProvisionState never clears the release's cause.
  `newRelay` refuses a lease while `held.farm.ReleaseDown` is set, naming that cause, ahead of its refusal on `Down`,
  so the farm takes no run of the hub and its gate runs stay on this machine.
  `State.DownReason` reports the same cause, ahead of `Down`.
- `ReleaseDown` is rebuilt for each connection, since `greet` makes a fresh `Farm` from each Hello.
  With `Options.Release` set, `greet` seeds it from the machine's own records:
  the dev cause when `Release.Production` is false and `lymrelease.Trusted` names a key with `Own` clear;
  otherwise the refused cause when the Hello's `ReleaseRunning` is not 0 and `lymrelease.ReadRefused` holds a serial equal to or above it;
  otherwise empty.
  An offer's verdict of dev or refused sets it, current or install clears it,
  and no install sets it to what that seeding rule gives at that time, so a pin that `trust` replaced clears a refusal and a bad offer clears no dev cause.
- A refused cause names the recorded cause and the way forward: a newer signed deploy whose `lym` passes the probe on this machine, until which its gate runs stay on this machine.
- `State` gains `BinarySHA256` (`binary_sha256,omitempty`), the SHA-256 of the `lym` binary the listener runs, which `Run` writes from `Options.BinarySHA256` at start; a record without it counts as another binary.
- `Options` gains `BinarySHA256`; `Release *lymrelease.Machine`, nil to ignore every offer;
  `RecordEvent func(what string)`, nil to record none;
  and `ReleaseFetchBound`, the longest a fetch may take from its request to its last chunk, `ReleaseFetchBound` when zero, which tests shorten.
- `control` hands a `FrameReleaseOffer` to `offer`, aside from the mux's reader, so the connection keeps reading through `Decide`, the fetch and the install.
  It calls `receiveChunk` for a `FrameReleaseChunk` on the reader itself, so each chunk is appended to its part's spool in arrival order;
  a file append is short.
  `offer` decodes the offer and runs `lymrelease.Decide`:
  no install and current log and record no event; every change of `ReleaseDown`, set or cleared, writes the record;
  install sends a `FrameReleaseFetch` and waits for the chunks `receiveChunk` spools into `lymtemp` files, one per part.
  A chunk of an unknown part, or whose offset is not the part's spooled length, abandons the spool with a warning.
  So does a fetch whose last chunk has not arrived within the fetch bound, or a dropped connection.
  An abandoned spool is removed, nothing is installed, and the farm's next offer, at its next connection, fetches again.
  An offer while a fetch or install is under way is dropped.
  Once every part is whole, `offer` runs `lymrelease.Install` under a context that the listener's end does not cancel (`context.WithoutCancel`), so a cancelled context never reads as a failed probe.
  An end that signals the listener's processes reaches the probe itself, which `Install` reports as interrupted and records nothing for.
  A `*ProbeError` sets `ReleaseDown` to the refused cause and calls `RecordEvent`.
  Any other install error is logged as a warning and marks nothing down: `Holds` stays false, so the farm's next offer installs again.
- `hub` counts an `Install` call under way, never a fetch, so a stalled fetch never holds the listener up.
  `drainWhen` waits for that count to reach zero before it calls stop, and `Run` waits for it before it returns on any end, a cancelled context and a given-up forward included.
  The wait covers the listener's own drain, a cancelled context, and a SIGTERM whose install ends within `runproc.EndRole`'s grace.
  The SIGKILL that follows the grace can cut an install part way, which D6 tolerates:
  a part-way install leaves a file whose hash differs from the manifest, and the next offer installs again.
  After a successful install the replaced `lym` drains the listener through its existing binary watch.
- `ReplaceListenerVerb` names the replacing start's verb under `lym gate farm`, which `tools/deploy` and `gatecli` both spell through it.
- `greetAs` takes the whole `Hello` it sends; `TestAFarmIsSentTheFarmServerBinaryBesideLymWhenItsBuildDiffers` passes its build in one.
  The update path is unchanged: the listener still sends its `lymfarm` until farm-release-swap lands, as the record's Goal states.
  D6's rule that a dev-stamped listener does not push belongs to the push that replaces the update path in farm-release-swap; this card leaves today's update path as it is.

The listener runs outside every tent, so it can write the install directory and the plugin cache; `Options.Release` is what bounds what an offer can change.
Only a release signed by the machine's trusted key passes `Decide`, and `Install` takes no part that differs from that release's manifest.
`doc.go` gains a Release section: the recorded serials and binary identity, the offer, fetch and install, the fetch bound, the release down cause and the wait for an install at the listener's end.
Its Drain section's sentence that a draining listener ends once no run is active names the wait for an install under way too.
`internal/gatecli/farmdoc.go`'s help text changes with it:
the listen verb's sentence that the listener ends once its active runs have names the install under way,
and the status text's "with the cause the farm gave" also covers a release cause the listener set.

Two tests start a listener with `startOnFreePort` and a `Release` machine in `t.TempDir()` with a pin of a test key, and play the farm through `greetAs`.

`TestAReleaseOfferShortOfTheProbeInstallsNothing`, tier0, holds the rows that never reach the probe, with `Release.Probe` nil:
the Hello's serials and the listener's binary identity land in the state record;
a dev-stamped machine fetches nothing, its down reason names the dev build, and a lease request over the socket is refused with that cause, still after the farm sends a ready ProvisionState;
an offer signed by another key fetches nothing and marks nothing down;
a fetch whose chunks stop is abandoned once a shortened fetch bound passes, and a later offer on a new connection draws a fetch request again, where the row ends.

`TestAProbedReleaseIsInstalled`, tier1, sits in its own file, `internal/farmlisten/release_probe_test.go`.
Its `Release.Probe` calls `lymrelease.RunProbe`, so it runs the real `quarry probe` verb, with rows:
a verified offer is fetched and installed, leaving the machine's `lym` and `lymfarm` with the release's bytes,
where the `lym` part is the binary `lymbin.Build(t)` returns
and the manifest's commit is read from that binary's own `quarry probe` envelope, through `lymbin.RunWithEnvSplit` from `t.TempDir()`;
a failed probe keeps the old `lym`, records the refused serial, calls `RecordEvent`, its down reason names a newer signed deploy, and a lease request over the socket is refused with that cause;
after that failed probe, a new connection whose Hello names the refused serial as running is down before any offer.
The failed probe's `lym` part is bytes that are no executable, under a manifest naming their digest, so `RunProbe` fails to start them.

`TestDownReason` gains a row: a farm whose `ReleaseDown` is set and whose `Down` is empty takes no run, its reason naming the release cause.
The tier0 test and row add about one and a half seconds to a tier0 run.

**ImpactSummary:** Within farmlisten: new record fields and options default to today's behaviour; `DownReason` and `newRelay` each gain one refusal ahead of `Down`; the one re-signed test helper has three callers in one test, all listed.
