```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set.

Findings:

1. **LOW**. Changed text: `cmd/lymfarm/main.go` package doc, "A duration below one second counts as one second, with a warning on standard error."
   - The sentence is wider than the code. `serveOptions` acts only under `if *testBackoff > 0`, so `0s` or a negative value is below one second but gets no floor and no warning, and the production backoff stands.
   - The same unqualified wording sits next to the "not a positive duration counts as none" rule in `internal/farmlisten/drain.go` (the `TestWaitEnv` comment, "one below a second counts as a second", and the `TestWait` doc, "A duration below one second is warned about and returned as one second"). It is also in `internal/farmlisten/doc.go` ("A replacement below one second counts as one second") and the `-test-backoff` bullet of `_lym/landing/summary.md`.
   - `Options.DrainWait` and `drainWhen` already scope the rule to positive values. Saying "a positive duration below one second" at the other sites makes them agree.

2. **LOW**. Changed text: `internal/gatecli/doc.go`, the removal of "The listener's test wait in the environment, when set, replaces that wait. It also replaces the drain wait of the listener it starts."
   - The `lym gate farm pair` paragraph now says only "first waits until it has drained", and nothing in that package doc says an environment value changes the verb.
   - The `internal/farmlisten/doc.go` Drain section covers the listener's own drain and `TestWait`, but not pair's wait for a replaced listener.
   - The behaviour is still stated at `pair.go:454` (`awaitListenerDrain`) and loosely in the `TestWaitEnv` comment ("each wait for a listener's drain"), so nothing stated is false. The removal was forced by the file-length ratchet (1035 lines). If the package-level mention is wanted, one sentence in `farmlisten/doc.go` naming pair's wait restores it.

3. **LOW**. Changed text: `_lym/landing/summary.md`, Design decisions, "The flows gain by not backing off, not by waking faster."
   - It states a gain as fact, while the Measurements section of the same file says "the medians do not isolate what the shorter waits save", and the after runs ran at lower load. The third after run (99.1 s) is above the before median (98.7 s).
   - Wording it as the mechanism ("a test wait can only save the backing off") would agree with the measurements.

No other stale twin found. The grep showed no remaining "100ms" or "fraction of a second" mention of the farm waits in code, patterns or package docs. The `pair.go:454` comment and the `farm_integration_linux_test.go:274` use of `farmTestWait` still hold. The after-run figures, median, longest run and load figures in the summary match the three runs.

Tool calls: 1. I grepped `internal/gatecli`, `internal/farmlisten`, `internal/farmserve`, `cmd`, `docs`, `pattern` and `manual` for stale test-wait mentions, because my context did not show those other sites. I created no throwaway repository.
