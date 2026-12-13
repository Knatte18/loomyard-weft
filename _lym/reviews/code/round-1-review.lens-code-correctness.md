```yaml
lens: code-correctness
outcome: reported
```

I reviewed the changed code through the code-correctness lens. I made one tool call and created no throwaway repository.

**Cases run, function by function:**
- `sessionParts`, record with no forks and no models list: there is one part, under the session's role, with the record's model and cost. Same as before. Correct.
- `sessionParts`, no forks, models list present: one part per model under the session's role. Same as before. Correct.
- `sessionParts`, forks and no models list (one model in all): the session entry is built from its counts, and the remainder is the record cost minus the forks' cost under the session's role. Correct.
- `sessionParts`, a model only forks ran on (test run r3, sonnet on session a): the token totals are equal, so the session's part is dropped. Correct, because a zero four-count sum means every count is zero.
- `sessionParts`, the session's own transcript has only zero-token messages on a model the forks used: the tokens are equal, so the part is dropped. Correct.
- `sessionParts`, model cost nil, forks priced on that model (session b in r3): the remainder is unpriced and the fork's known 0.5 adds. This matches the help text. The writer never produces this case, because `PriceMessage` fails only for a model it lacks, so forks on that model are unpriced too. Correct.
- `sessionParts`, a fork's cost is nil on a model: `take.unpriced` is set and the remainder is nil. Correct.
- `sessionParts`, rounding: `left = model cost − sum of fork costs`. Both sides are sums of the same per-message prices in a different order, so the error is only rounding on a real value. A real remainder is never near zero, because the session's own tokens are above zero and every listed price is above zero. Correct.
- `sessionParts`, the record's model differs from the forks' model and there is no models list: this double counts. See finding 1.
- `sessionModels`, a count is nil: it reads as zero. Only fallback records have nil counts, and those carry no forks. Correct.
- `forkModels` with no models list, and `tokensOf`: correct.
- `addRun` with part roles: a fork's unknown part marks its session unpriced in the fork-role group, and a run counts once per group. Correct.
- `fillFromTranscripts`, fork with no usage message (agent-c): empty tallies, so no entry and no merge. Correct.
- `fillFromTranscripts`, fork with only zero-token messages: it gets an entry with zero counts and cost 0. This matches "carries usage". Correct.
- `fillFromTranscripts`, the session's own transcript is empty but forks have usage: after the merge the session tallies are non-empty, so a record is written with `Model = end.Model` and the forks listed. This leads to finding 1.
- `fillFromTranscripts`, the locate or read fails: it returns false before any change, so `Forks` stays nil. Correct.
- `sumTallies`, a model is unpriced: the total cost is nil and that model's entry has a nil cost. Same as before. The pointers into the local `total` are safe. Correct.
- `mergeTallies`, a model new to `into`: a tally is created and the counts, cost and unpriced flag carried over. Correct.
- `tallyTranscript`, no pricer: tallies are unpriced, and zero-token messages are still counted in the message counts. Same as before. Correct.
- `ForkUsage` model in the test (agent-b: one m1 message, two m2 messages): the model is m2, and the models list holds m1 = 1/10/1 and m2 = 2/0/2. The per-model cost, the total cost (225) and the counts (17/150/9) match my hand arithmetic. Correct.
- `SubagentRole("", …)`: returns `-fork` or `-subagent`. See finding 2.
- `isFreshSubagent`: the same expression as the audit's old inline code. A missing meta, unparseable meta, empty `agentType`, fork type or `isFork: true` all give false. Correct.
- `ReadSession`, meta read: `readSubagentMeta(fork.Ref)` takes the `.jsonl` path and swaps in `.meta.json`. A missing meta gives a fork. It is the same reading as the audit's. Correct.
- `ReadSession`, nested subagents: `locateForks` reads `subagents/` flat, and each transcript is judged on its own meta. Correct as far as the flat layout holds.

**Findings:**

1. **LOW, design.** `internal/reportengine/costsplit.go:179-191`, together with `internal/shedadapters/sessionusage.go:45-51,320-333`.
   - When the session's own transcript has no usage message and its forks ran on one model, `record.Model` stays `end.Model`, the spec's model.
   - That model can be empty or an alias, unlike the transcript's full model id, and the record then has no models list.
   - `sessionParts` then looks up `taken` with the record's model and finds nothing. The session's role keeps the full cost, forks included, and each fork part adds that cost a second time, under another model key. The cost is counted twice in every split and in `totalUSD`.
   - Reach is narrow: the session's own transcript normally counts the spawning message, which carries usage.
   - Evidence: `sessionusage.go:48` (`Model: end.Model`), `sessionusage.go:331-333` (`dominantModel(mainMessages)` sets the model only when one is found), `sessionend.go:15` ("empty for the engine's default"), and `costsplit.go:181` (`taken[model.Model]`).

2. **LOW, design.** `internal/shedrun/usage.go:63-68` (`SubagentRole`), called at `internal/shedadapters/sessionusage.go:307`.
   - A session whose spec named no role has an empty `end.Role`, which is documented as reachable.
   - Its forks get the roles `-fork` and `-subagent`, and the report renders those as bare suffixes.
   - The session itself renders as "no data" through `nameOrNoData` at `costmarkdown.go:67`. So the fork rows of a role-less session show as `-fork` and are not named as belonging to an unknown role.
   - Evidence: `sessionend.go:13` ("Role is the spec's role segment, empty when the spec named none") and `usage.go:65-67`.

Tool calls:
- One grep of `internal/shuttleengine/sessionend.go` for `Model`, and of `dominantModel` in `sessionusage.go`. My context lacked what `SessionEnd.Model` holds and the body of `dominantModel`.
