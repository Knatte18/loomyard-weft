```yaml
lens: fix-consistency
outcome: reported
```

Checking the fix change set for agreement with its surroundings (lens: fix-consistency). I found four stale or garbled texts, all `LOW`, and nothing `MEDIUM` or `BLOCKING`.

1. **LOW**: `record.go` file header (and, more loosely, the `ghrec.go` package doc). The header was not updated for the new 401 drop.
   - It still says the Recorder "keeps every answer for a Recording".
   - The `Recorder` type doc and `keep` now drop a 401 answer that the same request follows at once.
   - The package doc's "It holds what GitHub answered, request by request" has the same small gap.
2. **LOW**: `ghrec.go`, `Exchange.Err` field doc. It was not updated for the F11 change in `record.go#RoundTrip`.
   - It says "the text of the transport failure the request met instead of an answer".
   - `Err` now also holds a failed read of an answer body: GitHub did answer, and the status and headers are discarded.
3. **LOW**: `recordings_realgithub_test.go`, the `t.Skip` message. Its twin was changed and it was not.
   - The `-ghrec.pr` flag help and `_lym/landing/summary.md` now say the title and body must each be six bytes or longer.
   - The skip message still says only "an open pull request whose title and body the test may set and restore".
   - An operator following it gets the `Fatalf` only after the pull request has been edited and restored.
4. **LOW**: `ghrec.go`, doc comment of `placeholdReferences`. The wording states the wrong replacement.
   - It reads "replaces … each of the request paths with its placeholder form, and "#" before the pull request's number with its placeholder", which says the `#` is what gets replaced.
   - The code replaces `#<number>` with `#{number}`, so the `#` stays and the number is replaced.

Outside my lens, noted only: when owner equals repo and the name is six bytes or longer, response bodies and readings still placehold both as `{owner}`. F10 asked only about request paths.

Extra tool calls: none.
