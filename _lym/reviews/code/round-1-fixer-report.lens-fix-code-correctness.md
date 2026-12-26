```yaml
lens: fix-code-correctness
outcome: reported
```

Task: code-correctness check of the fixer's change set.

no findings

I traced these paths:
- **F1/F2:** `owedLine`'s new `refused` result has one caller, `summarisePushes`, which handles it on every return. The wake hold gives the intended result for one wake, repeated sleeps and a standing refusal. The extended subtest was seen to fail with the exemption removed.
- **F3:** a forward that is delivered drops the answerer entry (`addForward`, `internal/relayengine/relay.go:150-160`). So the widened `answeredQuestionOf` batches notices only while the question is unsent or still with its answerer.
- **F4:** a sleep the dobby records at this tick ends exactly at `now`, so it still counts. A sleep ending in the future no longer does.
- **F5–F7:** only log messages and comments changed, so no caller or test is affected.

No throwaway repositories created.

Tool calls:
- `grep` around `delete(record.Answerers, ...)` in `internal/relayengine/relay.go`: my context had not shown how a dispatch removes an answerer entry.
