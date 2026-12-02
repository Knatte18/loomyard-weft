```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

I checked the one finding whose premise is a set: F2, the readers of `Result.APIError`. The reader set is covered.
- `internal/sheddriver/tackler.go:331`, `internal/shedarbiter/call.go:379` and `internal/weaverengine/strand.go:224` branch on `OutcomeAPIError` before reading `APIError`.
- `internal/shedadapters/multillm.go:239-242` gates on `DeathCause`.
- `internal/shuttlecli/run.go:193-198` is the only reader that printed `APIError` without checking the outcome. It now prints `deathCause` beside it.
- A search for the `apiError` key in non-test Go found no other printer.
- The only non-Go match for `apiError` is `docs/research/no-fake-other-modules/shuttle-reed.md`, a research doc. I did not read it, so I can't say whether it lists `lym shuttle run`'s output keys.

F1 (one test row) and F3 (the blast-radius line) name no set.

No throwaway repositories created.

Tool calls:
1. `grep` for `APIError`/`apiError` in non-test Go. It was truncated by `head -40`, so I could not tell whether it had found every reader.
2. `grep` for result-typed `APIError` readers and `deathCause`/`DeathCause` sites, to list every reader and consumer.
3. `grep` for `apiError` in `.md`/`.yaml`/`.json` and the outcome checks before each reader, because my context lacked docs and the guard lines.
