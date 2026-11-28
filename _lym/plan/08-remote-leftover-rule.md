# Card 8 — remote-leftover-rule

**Create:**
- `plan:internal/fabriccore#WeftLeftoverFacts` -> `type WeftLeftoverFacts struct`
- `plan:internal/fabriccore#WeftLeftoverVerdict` -> `type WeftLeftoverVerdict struct`
- `plan:internal/fabriccore#WeftLeftoverFact` -> `type WeftLeftoverFact string`
- `plan:internal/fabriccore#WeftFactOriginBehindLocal` -> `const WeftFactOriginBehindLocal WeftLeftoverFact = "origin_behind_local"`
- `plan:internal/fabriccore#WeftFactLocalBehindOrigin` -> `const WeftFactLocalBehindOrigin WeftLeftoverFact = "local_behind_origin"`
- `plan:internal/fabriccore#WeftFactTagCovers` -> `const WeftFactTagCovers WeftLeftoverFact = "tag_covers"`
- `plan:internal/fabriccore#JudgeWeftLeftover` -> `func JudgeWeftLeftover(facts WeftLeftoverFacts) WeftLeftoverVerdict`
- `plan:internal/fabriccore#JudgeWarpLeftover` -> `func JudgeWarpLeftover(tip string, live, ancestorOfHead bool) (adoptTip string, onOrigin, refused bool)`
- `plan:internal/fabriccore_test#TestRemoteLeftover` -> `func TestRemoteLeftover(t *testing.T)`

**Edit:**
- `internal/fabricengine#probeWeftLeftover`
- `internal/fabricengine#probeLiveLocalWeft`
- `internal/fabricengine#judgeWarpLeftover`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#weftLeftover`
- `internal/fabricengine#ErrRemoteLeftover`
- `internal/fabricengine#remoteArchiveTags`
- `internal/fabricengine#TestErrRemoteLeftoverError_NamesTheDeleteOfTheFullOriginRef`
- `internal/fabricengine/doc.go`

**Intent:** Move the leftover judgements of `remoteleftover.go` into `internal/fabriccore`'s new `remoteleftover.go`.

`WeftLeftoverFacts` holds what `probeWeftLeftover` and `probeLiveLocalWeft` read: whether a local records branch exists, origin's tip, the slug's archive tags on origin with their targets, and the ancestry answers (origin's tip behind or equal to the local tip; the local tip behind origin's; origin's tip equal to or below each tag's target), each read only on the path today's code reads it, so Add starts no more git processes.
`JudgeWeftLeftover` returns today's answer: origin absent; live with nothing to do; live with a fast-forward target; a replaceable leftover with its tip and covering tag; live because no tag covers it; or a divergence to refuse.
Because an ancestry answer is read only once the earlier facts ask for it, each such answer is held as a `*bool`, nil while unread, and each tag's cover answer likewise.
The engine reads in the order the verdict needs: `WeftLeftoverVerdict` carries the next fact to read in its `Next` field, a `WeftLeftoverFact` naming one of the three ancestry answers, and for `WeftFactTagCovers` its `NextTag` field names the tag whose cover answer to read; an empty `Next` marks a final verdict.
`TestRemoteLeftover` covers each step, with rows over facts read up to each point.
`JudgeWarpLeftover` is today's `judgeWarpLeftover` decision over the tip, the liveness and whether the tip equals or is an ancestor of HEAD.
`ErrRemoteLeftover` and its message stay in the engine, since callers outside fabric match its type; the engine builds it from a refusing verdict with today's fields.

**Tests.** `internal/fabriccore`'s new `remoteleftover_test.go` is tier0, about 0.05 seconds added to one tier0 run.
`TestRemoteLeftover` holds each verdict of both judgements.
`TestErrRemoteLeftoverError_NamesTheDeleteOfTheFullOriginRef` stays for the message.
Add's tier1 tests, which part 6 restructures, keep covering the probes over git; this card changes no test of them.

**ImpactSummary:** Unexported probes of `remoteleftover.go` call the core; `RecordsBranchLive`, Add and `ErrRemoteLeftover` keep their signatures and texts.
