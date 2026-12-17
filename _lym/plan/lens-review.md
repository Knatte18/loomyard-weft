# Lens review of the plan

Every fork returned its report: coverage, row-validity, forced-edits, guard-reach and way-forward.
Card numbers are today's.
The reports number the cards before `17-retire-root-copies` was inserted, so their cards 17 and 18 are 18 and 19 here.

## Findings

- coverage 1, way-forward 1 — BLOCKING — `PATTERN.md` grows past the headroom line on card 19: fixed as proposed.
  The parent recorded `changes` decisions that shorten eight other entries, and card 19 fences their lines, which save 439 bytes against 431 of growth.
- coverage 2, guard-reach 1, way-forward 2, forced-edits 4, row-validity 3 — BLOCKING — the own-user flows of `internal/farmlive` reach the `servedLanguages` panic: fixed as proposed.
  Card 14's `TestMain` calls `UseLanguages`, and its options set the floors and `TempDir`.
  Card 12 states what a nil `TempDir` and an empty floor mean.
- coverage 3 — MEDIUM — the boot id file's path is deferred with no recorded decision: fixed as proposed.
  The parent recorded the deferral to the peer service's part.
- coverage 4, way-forward 4, row-validity 7 — MEDIUM — the container lacks the test binary and the entry's files: fixed as proposed.
  Card 18 copies both to `/opt/lymnet-test`, readable by `lymfarm`, and hands the init a listening descriptor in place of a shared directory.
- coverage 5 — LOW — `Job` has no toolchain: fixed as proposed, with a `Toolchain` field on card 10 that the prebuild reads.
- coverage 6 — LOW — a channel's name does no work on the wire: fixed differently.
  Not made: routing frames by name. The farm's frame numbers are frozen (`internal/farmwire/messages.go:36`), and a frame that carries a name would have no caller in this part, which `PATTERN-test-only-code` forbids.
  Instead card 19's background holds the list of channels with their frame types, and `Run` refuses two channels that claim one type (card 9).
- coverage 7 — LOW — the lease client leaves `gateslot` without the record's word: fixed as proposed; the parent recorded the move, and card 16 corrects `PATTERN-gate-farm.md`.
- coverage 8 — LOW — the skip test does not drive the skip: fixed as proposed.
  Card 18's test calls `StartSSHD` with `newuidmap` absent from `PATH` and wants the literal the farm's rerun rule matches.
- guard-reach 2 — MEDIUM — `Receive` may run with no `Open` before it: fixed as proposed on card 9, where `Receive` takes the link.
- guard-reach 3, way-forward 5, row-validity 9 — LOW — the skip's farm-run branch is unreachable, and its signature cannot tell the causes apart: fixed as proposed.
  The flow test has no skip of its own, and `sshdLacks` words `no_new_privs`, a missing range and a missing program apart.
- guard-reach 4 — LOW — a package under `lymnet/internal/` could carry the network layer to the farm layer: fixed as proposed on card 19.
- way-forward 3 — MEDIUM — the start that stores the pairing could take a pushed release and replace the test process: fixed as proposed.
  Card 14 ends that start before anything listens on the pairing's address.
- way-forward 6 — LOW — `storeOnFarm` is needed in both packages: fixed as proposed; card 14 writes it in `internal/farmlive` over `netkit.Pin` and `netkit.Hold`.
- way-forward 7 — LOW — two messages name no next step: fixed as proposed on cards 11 and 19.
- forced-edits 1 — BLOCKING — `modules.go` holds the literal `go.mod` and no exemption: fixed as proposed on card 16.
- forced-edits 2 — BLOCKING — two `gatecli` tests build a `DependencySource`: fixed as proposed on card 9.
- forced-edits 3 — BLOCKING — the bind refusal's test loses its key: fixed as proposed; `farmkit.ListenerOptions` sets `AddrKey` on card 9.
- forced-edits 5 — MEDIUM — the new spawning functions are unknown to the tier guard: fixed as proposed on cards 2, 4, 11 and 18.
  `farmstart.Install` is left out, since it copies a file and starts nothing.
- forced-edits 6 — MEDIUM — root functions lose their last caller: fixed as proposed for five of the six, on the new card 17.
  `gitexec.VersionLine` stays: `internal/machinesetup/probe.go:57` calls it.
- forced-edits 7 — MEDIUM — the two kind lists have test callers alone: fixed as proposed; card 7 admits them in `testOnlyCodeAllowed`.
- forced-edits 8 — LOW — the moved tests still read `langtable.ResultsJUnit`: fixed as proposed on card 15.
- forced-edits 9 — LOW — `PATTERN-cli-cobra.md` lists what `peercli` calls: fixed as proposed on card 1.
- row-validity 1 — BLOCKING — the log file test wants a line only `gaterun` writes: fixed differently.
  The finding proposes no change. Dropping the assertion would break the criterion that the moved tests assert the same.
  Instead `farmstart.Jobs` logs the same line (card 11).
- row-validity 2 — BLOCKING — `TestRun`'s floor row loses its floor: fixed as proposed; card 12 edits `options`.
- row-validity 4 — MEDIUM — the state names a refused serial only after a reconnect: fixed as proposed on card 14, with a listener restart and the corrected claim on the repin.
- row-validity 5 — MEDIUM — the row of a `lym` the machine holds already proves nothing: fixed as proposed on card 14, which wants the recorded serial and a server of another build.
- row-validity 6 — MEDIUM — the provision tests lose their end marker: fixed differently.
  The finding names a later frame or state as the marker. No such frame exists for a farm that is sent nothing.
  Instead card 9 gives both tests a synchronous call: `Open` over `NewHeldLink`, and `hub.openChannels`.
- row-validity 8 — MEDIUM — the logins need a known-hosts file and `ExitOnForwardFailure`: fixed as proposed on card 18.
- row-validity 10 — LOW — `TestServedLanguages_…` would compare its input with itself: fixed as proposed; card 12 deletes it.
- row-validity 11 — LOW — the stand-in's refusal has a test of its own: fixed as proposed; it becomes an assertion of card 12's contract test.
- row-validity 12 — LOW — the contract test compares refusal texts: fixed as proposed on card 12.
- row-validity 13 — LOW — a short wait bounds a success case: fixed as proposed on card 3.

## Found while judging

- `TestAProbedReleaseIsInstalled` shares more helpers with `internal/farmlisten`'s tests than card 14 named.
  The card now makes each a kit function.
- A kit may assert nothing, so the planned `farmkit.RequireRefusal` is `RefusalReason`, and each test judges for itself.
