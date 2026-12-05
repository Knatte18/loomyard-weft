# Card 5 — farm-results-wire

**Create:**
- `plan:internal/farmwire#JUnitFileEnv` -> `const JUnitFileEnv = "LYM_JUNIT_FILE"`
- `plan:internal/farmwire#FrameResultsChunk` -> `const FrameResultsChunk FrameType = 17`
- `plan:internal/farmwire#ResultsChunk` -> `type ResultsChunk struct`
- `plan:internal/farmwire#MaxResultsFileBytes` -> `const MaxResultsFileBytes = 32 << 20`

**Edit:**
- `internal/farmwire#ProtocolVersion`
- `internal/farmwire#MaxChunkBytes`
- `internal/farmwire#RunRequest`
- `internal/farmwire#SocketMessage`
- `internal/farmwire#Mux.Serve`
- `internal/farmwire_test#TestMux`
- `internal/farmwire_test#TestDecodePairing`
- `internal/farmlisten_test#TestSocket`
- `internal/farmlisten#TestLeaseOfAFarmOfAnotherProtocolIsRefused`
- `internal/farmlisten_test#TestDownReason`

**Extends:**
- `internal/farmwire/doc.go`

**Intent:** Add the wire pieces a farm run of a `results: junit` tier needs to send its JUnit file back (D3).

`JUnitFileEnv` is the one name of the variable the farm sets to the file's path and the hub renders into the command line.
`RunRequest` gains `JUnitResults bool` (`json:"junit_results,omitempty"`), which asks the farm for that file.
`ResultsChunk` carries one piece of it, `Offset int64`, `Data []byte` and `Last bool`,
as `UpdateChunk` carries a piece of a farm server binary, each of at most `MaxChunkBytes`;
a file of no bytes travels as one chunk with no data and `Last` set.
`FrameResultsChunk` is its frame type, from farm to caller, with the run's id, ahead of the run's end frame.
`MaxChunkBytes`' doc names both chunk kinds.
`MaxResultsFileBytes` is the 32 MiB the farm sends at most; a frame body is capped at `MaxFrameBytes`, so the file cannot ride in `RunResult`.
`SocketMessage` gains `ResultsChunk *ResultsChunk` (`json:"results_chunk,omitempty"`), the same chunk on the listener's unix socket.
`Mux.Serve` hands a `FrameResultsChunk` to the receiver registered for its run id, as it does run data and run end frames.
`ProtocolVersion` goes from 9 to 10, since the frame and the field change what the two ends exchange.

Tests:
`TestDecodePairing`'s `FrameTypeValues` pins 17 for `FrameResultsChunk`;
its `FieldNames` subtest pins `junit_results` among `RunRequest`'s fields, `results_chunk` among `SocketMessage`'s,
and `offset`, `data` and `last` for `ResultsChunk`, which joins the test's `//lym:seam` markers;
`TestMux` gains a row in which a results chunk reaches its run's receiver;
`grep -rn "protocol 9" internal` finds the three farmlisten tests that assert the version's text,
`TestSocket`, `TestLeaseOfAFarmOfAnotherProtocolIsRefused` and `TestDownReason`, which take `protocol 10`.
The rows add under 0.05 seconds to one `tier0` run.
`doc.go`'s Frames section gains the results chunk frame.

**ImpactSummary:** Additive wire fields, one frame type and a protocol bump; the three farmlisten tests that pin the version's text change, and older peers are refused as before.
