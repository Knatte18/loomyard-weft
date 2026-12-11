No findings.

- N1 set (exemptions of `internal/loomcli/brokerrun.go`): exactly two, `handWrittenForwarder` at `internal/shuttleengine/promptengine_enforcement_test.go:27` and `skippedPlaces` at `internal/shuttleparity/producers_test.go:81`. The empty commit's trailers name both.
- N2 set (sites that skip a run on a failing per-run read): `handlerfacts.go` is consistent. The doc comment on `brokeredRuns` lists the unlistable-records case. The new Warn matches the result-read Warn. No doc in `docs/` describes this behaviour.

Throwaway repositories created: none.

Tool calls made:
1. One Bash call with two greps: `brokerrun.go` exemptions in Go files, and related wording in `internal/strandbroker` and `docs`. The context held neither set of matches.
