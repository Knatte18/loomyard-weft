```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, whether the fix covers every member of each set-premised finding.

**Findings left unchecked:** none. I reran F9's search with a tool call and checked the other set-premised findings (F2, F4, F6, F7, F8, F10, F11) against the code already in context.

**Findings**

1. **LOW. `ghrec.go`, `keptHeaders` and its doc.**
   - The new doc says the list holds "the ones go-github reads to decode, page, follow and classify an answer", but one classifying header is missing.
   - go-github's `CheckResponse` reads `X-Github-Otp` (`github.go:45`, `:1436`) to turn a 401 into a `TwoFactorAuthError`.
   - A token client is unlikely ever to receive it, so either add the header or narrow the doc.
   - The other headers read at `github.go:821` and `:912` (token expiry, `X-From-Cache`) do not classify an answer.

2. **LOW. `record.go`, `Recording`, `exchange.Query = mapQuery(exchange.Query, placeholdText)`; F4's set of places where a short value stays literal.**
   - A query value that is a short bound value as a whole is still not placeheld; `FindOpen` sends `base=main`.
   - Such a recording misses on replay under another base, and an error text naming that URL keeps `base=main` too.
   - The new package doc states this ("such as in a query ... stays as it is"), so no claim is false. F4's replay-failure premise is only closed for paths and `#N`.
   - No current scenario sends such a query.

3. **LOW. F6's set: "the scenario over a real `pullrequest.Client`".**
   - This member still has no failing row at any gate: `TestRecordings_Replay` still runs no subtest, and the new tests cover only `Replay.Client`, `Names`, `Embedded` and `NewReading`.
   - `editPullRequest`'s new behaviour (no edit after a failed `Status`, restore under a cancelled context) is therefore also unexercised.
   - It needs a recording that does not exist yet, so the fixer-report should say this member stays open rather than count F6 as wholly covered.

**Tool calls**
- One `grep` of go-github v75 `github/github.go` for the response headers it reads; my context held only parts of that file, not every header read.
