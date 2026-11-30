# Card 3 — run-record-seams

**Create:**
- `plan:internal/fabriclayout#RunStatusRows` -> `type RunStatusRows struct`

**Extends:**
- `internal/fabricengine#RunRecordPaths`
- `internal/fabricengine#StatusCodec`
- `internal/fabricengine/doc.go`

**Edit:**
- `internal/fabriccli#runRecordPaths`
- `internal/fabriccli#statusCodec`
- `internal/fabriccli_test#TestInstallRequiredSeams`
- `internal/fabricengine#installRunRecordPaths`
- `internal/fabricengine_test#newTakeoverFixture`

**Uses:**
- `internal/fabriclayout/doc.go`
- `internal/fabriccli/doc.go`

**Intent:** Widen the required seams so the rest of this part can cut `internal/shedengine` and `internal/shedrun` out of `codetipsettle.go`, `upstreamrun.go`, `replay.go` and `pull.go` (D13).
No caller of the new fields exists yet; cards 4 and 5 add them.

`fabriclayout.RunStatusRows` is fabric's verdict of a run status record for a replay's Finalize check (D13's "a verdict fabric defines"):
`CurrentProducer string`, `State string` and `HistoryProducers []string`, the producer of each history entry in order.

New fields, each a function or value in fabric's own vocabulary:

- `RunRecordPaths.RunsRootRel func() string`: the slash- or OS-separated path of the runs root relative to an anchor, today's `shedrun.RunsRootRel()`.
- `RunRecordPaths.RunDirRel func(l *lymcwd.Location, runID string) string`: one run's record directory relative to the anchor, today's `shedrun.RunDirRel(l, runID)`.
- `RunRecordPaths.SelfRunID string`: the run ID of a pair's own run, today's `shedrun.SelfRunID`.
- `StatusCodec.Unfinished func(data []byte) (bool, error)`: whether a status record names a state other than done.
  It decodes with `encoding/json` into `shedengine.Status`, as `UpstreamRunUnfinished` decodes today, so a record that does not parse is the same error.
- `StatusCodec.Rows func(data []byte) (fabriclayout.RunStatusRows, error)`: the record's current producer, state and history producers.
  It decodes with `encoding/json` the same three keys today's `runStatusRows` declares, `current_producer`, `state` and `history[].producer`, tolerating every other key, so it accepts and refuses exactly what `readRunStatusRows` does.
- `StatusCodec.Rewind func(data []byte, statusPath, lockPath string) (parseErr, writeErr error)`: writes the status record `data` holds at `statusPath` under the lock at `lockPath`.
  It parses `data` with `shedengine.ParseStatusTolerant` and writes the result with `state.WriteJSON(statusPath, lockPath, status)`, as `ReturnToPreviousTransition` does today, so a key the file holds that shed's status type does not declare is kept (D13: the rewind write runs in the adapter, since `internal/state` keeps unknown keys by the written Go type).
  Bytes that do not parse return `parseErr` with nothing written; a failed write returns `writeErr`.
  Each is returned unwrapped, so the caller words them apart as today's code does: `parse the status of %q at %s` and `write the status of %q as the previous transition left it`.

`internal/fabriccli`'s `runRecordPaths` and `statusCodec`, which `InstallRequiredSeams` installs, fill them from `shedrun.RunsRootRel`, `shedrun.RunDirRel`, `shedrun.SelfRunID` and the three closures above.
A required seam stays one struct per setter, and `fabriccore.RefuseUnsupplied`'s rule is unchanged.
A test that installs a struct of its own fills every field a verb it runs reads: the two partial installs in `internal/fabricengine`'s tests, `installRunRecordPaths` and `newTakeoverFixture`, gain `RunsRootRel`, `RunDirRel` and `SelfRunID` under their own roots, beside the fields they set today.
`newTakeoverFixture` (`takeoverrun_integration_test.go:49`), which sets only `TreeStatusRel` today, also gains `StatusFile`, a path under the fixture's own record root beside the one `TreeStatusRel` names;
`installRunRecordPaths` already sets it.
So the replays cards 5 and 6 route through these fields, the Finalize check's `StatusFile` read included, read a path of the test's own and never a nil function.

`TestInstallRequiredSeams` (tier1, sequential) gains rows over the installed adapter against shed's real data, as D13's adapter test asks:
a status `shedengine`'s own writer wrote in state `running` reads `Unfinished` true and one in state `done` reads false;
the running record's `Rows` names its current producer, its state and its history producers in order;
bytes that are not JSON make `Unfinished` and `Rows` return an error, and make `Rewind` return a `parseErr` with the file at `statusPath` left as it was.
`RunsRootRel`, `RunDirRel` and `SelfRunID` are compared with the `shedrun` values they stand for.
`Rewind`'s kept undeclared key is pinned by card 1's `KeepsTheStatusFileBytes` row once card 4 wires the rewind, so this test takes no row of it.
The rows add nothing to a tier0 run.

`internal/fabricengine/doc.go`'s `# Required seams` section names the new fields in its sentence on what each seam supplies.

**ImpactSummary:** six fields join two seam structs and one layout type is added; `internal/fabriccli`'s installer and its tier1 test change, two partial test installs in `internal/fabricengine` fill the new fields, `newTakeoverFixture` also gains the `StatusFile` it lacked, and no verb reads the new fields yet.

**Commit:** 3: fabric: widen the run-records and status codec seams for the pull and replay cut
