# Card 3 — farm-pin-and-records

**Create:**
- `plan:internal/farmserve#releaseStore` -> `type releaseStore struct`
- `plan:internal/farmserve#newReleaseStore` -> `func newReleaseStore(installDir, buildID string) *releaseStore`
- `plan:internal/farmserve#releaseStore.running` -> `func (s *releaseStore) running() (lymrelease.Signed, lymrelease.Manifest, bool)`
- `plan:internal/farmserve#releaseStore.hello` -> `func (s *releaseStore) hello(hello *farmwire.Hello, pending uint64)`
- `plan:internal/farmserve#releaseStore.take` -> `func (s *releaseStore) take(held farmwire.ReleaseHeld) (string, error)`
- `plan:internal/farmserve#releaseStore.repin` -> `func (s *releaseStore) repin(repin farmwire.Repin) (bool, error)`
- `plan:internal/farmserve#releaseStore.watch` -> `func (s *releaseStore) watch() (<-chan struct{}, func())`
- `plan:internal/farmserve#RefuseStoredRelease` -> `func RefuseStoredRelease(installDir, cause string, promote bool) error`
- `plan:internal/farmserve#keepsPrevious` -> `func keepsPrevious(installDir string) bool`
- `plan:internal/farmserve#updateRecord.refuseRelease` -> `func (r *updateRecord) refuseRelease(build string, serial uint64, cause string)`
- `plan:internal/farmserve#connection.takeReleaseHeld` -> `func (c *connection) takeReleaseHeld(body []byte)`
- `plan:internal/farmserve#connection.takeRepin` -> `func (c *connection) takeRepin(body []byte)`
- `plan:internal/farmserve#TestFarmReleaseRecords` -> `func TestFarmReleaseRecords(t *testing.T)`

**Edit:**
- `internal/farmserve#refusedBuild`
- `internal/farmserve#updater`
- `internal/farmserve#updater.connected`
- `internal/farmserve#restorePrevious`
- `internal/farmserve#serveStored`
- `internal/farmserve#dialer.serve`
- `internal/farmserve#connection`
- `internal/farmserve#connection.control`
- `internal/farmserve/doc.go`
- `internal/farmserve#updaterIn`
- `internal/farmserve#TestRestorePreviousWithNoPreviousBinaryRestoresNothing`

**Uses:**
- `internal/farmserve#updateRecord`
- `internal/farmserve#updateRecord.refuse`
- `internal/farmserve#changeUpdateRecord`
- `internal/farmserve#readUpdateRecord`
- `internal/farmserve#connection.refuseRuns`
- `internal/farmserve#callerPair`
- `internal/farmserve#connectionOn`
- `internal/farmserve#receiveEach`
- `internal/farmserve#closedBy`
- `plan:internal/farmwire#ReleaseHeld`
- `plan:internal/farmwire#Repin`
- `plan:internal/farmwire#ReleaseRefusal`
- `plan:internal/farmwire#FrameReleaseHeld`
- `plan:internal/farmwire#FrameRepin`
- `plan:internal/lymdirs#FarmPreviousReleaseDirName`
- `plan:internal/testkit/releasekit#Signer`
- `plan:internal/testkit/releasekit#Release`
- `plan:internal/testkit/releasekit#Plugin`

**After:**
- `2-listener-reports-and-pushes`

**Intent:**
Give the farm its pin, its stored release, the release serials of its Hello, its refused releases and the previous-release rule (D4).
The push that fills the store comes in card 4 and the offer in card 5.

`releaseStore` keeps the farm's release records in the install directory through `lymrelease.Dirs{State: installDir}`.
The pin is `lymrelease.ReadPin` and `WritePin` there, and the stored release is `ReadRelease` and `WriteRelease` in its release directory.
The record of the release whose `lym` `lymfarm.previous` holds is a release directory of its own under `lymdirs.FarmPreviousReleaseDirName`.
Every change of the pin and of the stored or previous release runs under a write lock through the `lock` package, the install lock.
Its file is `<install dir>/` joined with `lymdirs.ReleaseInstallLockName`, beside `lymdirs.ReleaseDirName` and never inside it, since a promotion renames that directory.
The start script's refuse mode (card 6) and the server never write at once (PATTERN-lym-files).
`buildID` is `Options.BuildID`.

- `watch` returns a channel that takes one pending signal for a release the store stores, and the call that ends the watch.
  Card 5 sends the signal and watches it.
- `running` returns the stored release when it verifies against the pin for this platform and its `LymSHA256` equals the build id; that is the release the farm runs.
  No pin, no stored release, a release that does not verify, or one whose `lym` the farm does not run gives false.
- `hello` fills the Hello's `ReleasePin` and `ReleasePinMachine` from the pin, `ReleaseRunning` from `running`, `ReleasePending` from `pending`,
  and `ReleaseRefused` and `ReleaseRefusals` from the update record's refused releases whose serial is above the running one.
  `dialer.serve` calls it with a pending serial of 0; card 4 passes the updater's.
  This card does not set `Releases`, so no listener reports to the farm until card 4 makes it take pushes.
- `take` handles a listener's `ReleaseHeld`.
  With no pin and a non-empty key it writes the pin from that listener (D4's first linked listener).
  It rereads the pin under the install lock and writes there, so of two listeners' first frames one key is pinned and the other listener is refused as below.
  Its error is that of the pin write, which the connection keeps for card 4's refusal of a push to a farm with no pin.
  With a pin and a different non-empty key it returns the refusal naming the farm's pinned key and machine, the listener's key and machine, and the way forward:
  `lym gate farm start --repin` from a machine whose key the farm is to pin.
  `connection.takeReleaseHeld` decodes the frame and, on a refusal, calls `connection.refuseRuns` aside, as `requestUpdate` sends.
  An empty key changes nothing: an unlinked machine is judged by build alone (D5).
  A frame that does not decode, or whose key does not parse, is logged and dropped, as `requestUpdate` drops one.
- `repin` handles a `Repin` frame, which reaches the farm only on a connection whose hub's token passed the handshake.
  A key equal to the pinned one changes nothing, keeping the stored release and the refused records.
  Another key replaces the pin, drops a stored release and a previous-release record that do not verify against it, clears every refused entry of the update record, and reports true.
  So the farm offers nothing until a release signed by the new key arrives.
  `connection.takeRepin` then closes that connection, so its listener connects again and its next Hello names the new pin.
  A frame that does not decode or parse is logged and dropped.
- `updateRecord.refuseRelease` records a refused build together with the release serial, through `refusedBuild`'s new `Serial uint64` (`json:"serial,omitempty"`).
  It keeps `refuse`'s ordering and bound, so the start script's grep of the record for a build still finds it.
- `RefuseStoredRelease` is the one step that gives up the stored release.
  Under the install lock, it records the stored release's build and serial as refused with `cause`, and writes the record or returns its error.
  With `promote` and a previous-release record, it then makes that record the stored release by directory renames:
  the release directory moves aside, the previous-release directory takes its name, and the moved one is removed.
  Without `promote`, or with no previous-release record, it drops the stored release and the previous-release record.
  A call that finds no stored release but a previous-release record, as a promotion cut short between its renames leaves, finishes the promotion with `promote` and records nothing.
  It returns an error, changing nothing past the failed step, when a write fails.
  `restorePrevious` (Go) and the start script's refuse mode (card 6) both call it.
- `restorePrevious`: when `running` names the release whose `lym` the swapped start runs, it calls `RefuseStoredRelease`, with its start-probe refusal as the cause and `promote` set when the previous binary exists, before it puts that binary back.
  So a swapped start that fails with no previous binary has recorded the release's build and serial and dropped it before it exits (D4).
  When `RefuseStoredRelease` fails, `restorePrevious` puts nothing back and returns the error, whose way forward is to free the install directory of whatever blocks the write and start the farm again; the swapped start then exits with it.
  With no release running it records the build as today; an entry `RefuseStoredRelease` wrote stays as it is, serial included.
- `keepsPrevious` reports whether `lymfarm.previous` exists and hashes to the previous-release record's `LymSHA256`.
- `updater.connected` keeps the previous binary at a swapped start's first connection when `keepsPrevious` holds.
  Otherwise it removes it with the previous-release record, as today (D4).
- `updater` holds the store, which `serveStored` makes from `Options.InstallDir` and `Options.BuildID`.
  Every updater is built with a store: `serveStored` in the server, and the test helper `updaterIn`, which gives its updater a store over its install directory and options.
  A connection whose dialer holds no updater, as `connectionOn` builds one, is driven only by tests that send no release frame; `TestFarmReleaseRecords` sets its dialer's updater from `updaterIn`.
- `connection.control` routes `FrameReleaseHeld` to `takeReleaseHeld` and `FrameRepin` to `takeRepin`.

`internal/farmserve/doc.go` gains a `# Release` section on the pin, the stored and previous release, the Hello's release fields, the refused releases and the repin.

Tests:
- `TestFarmReleaseRecords` (tier0) drives `connection.control` over `callerPair` and `connectionOn`, its dialer's updater set from `updaterIn` over a temporary install directory, with `releasekit` releases.
  A row that checks a Hello calls `releaseStore.hello` on the updater's store, since only `dialer.serve` builds one. Rows:
  - A first `ReleaseHeld` with a key pins it, and the Hello names it.
  - A `ReleaseHeld` of another key is refused runs with a provision state naming both keys.
  - A repin to the pinned key keeps the stored release and the refused entries.
  - A repin to another key drops the stored release signed by the old key and clears the refused entries; `closedBy` sees the connection closed, and the Hello names no running release.
  - `RefuseStoredRelease` with `promote` and a previous-release record makes it the stored release and records the failed build and serial.
  - `RefuseStoredRelease` without a previous-release record drops the stored release and records it.
  - `RefuseStoredRelease` finding no stored release and a previous-release record makes that record the stored one and records nothing.
  - `connected` keeps a previous binary that is the previous release's `lym` and removes one that is not.
  - The Hello's refused serials hold only those above the running serial, each with its cause in `ReleaseRefusals`.
  It adds about 1 second to one tier0 run.
- `TestRestorePreviousWithNoPreviousBinaryRestoresNothing` (tier0) gains a row: its install directory stores a release whose `lym` is the start's own build, with no previous binary.
  `restorePrevious` restores nothing, the update record names the release's build and serial, and the release directory holds no release.
  Its existing row, with no stored release, holds as it stands.
  The row adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** new release records in `internal/farmserve` behind the updater; `restorePrevious` and `connected` gain the release rule; Hello gains its pin and serial fields; `updaterIn` builds its updater with a store; no caller outside `farmserve` changes.

**Commit:** 3: Pin the farm's release key and keep its release records
