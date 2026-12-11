```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's change set (F1, F2, F3) through the fix-code-correctness lens.

no findings

What I checked:
- **`boundFallback` (F1).** I ran three inputs through it, each read once the call returns:
  - err nil gives "".
  - err set while ctx is cancelled gives "", so a cancel never reads as passing the bound.
  - err set while `dependencyCtx` has hit `DeadlineExceeded` gives the bound's fallback text.

  In the extra-language loop, a group that stalls now returns a fallback before anything is sent. A failure that is not about the deadline still logs a warning and continues, as the doc comment says.
- **The new test row (F1).** Own-language missing is nil, so `stalledTree{language: "dotnet"}` returns an empty archive for "". The "dotnet" group stalls until the 1ms bound passes, and `checkFallback` needs a non-empty fallback. With the loop's check taken out, the row's fallback is "" and the row fails, which is what the fixer's red-check run showed at farmattempt_test.go:151. The existing `stalledTree{}` row still stalls on the run's own language.
- **`run` in farmlisten (F2).** `exec.ErrWaitDelay` is returned only when the program exited 0 and a child still held its pipes. The program's stdout was drained during the delay, so setting err to nil keeps a whole result. A program killed when ctx ends exits with a non-zero status, so it still returns an error, and it does so within `toolchainWaitDelay`.
- **Fetch client (F3).** `http.DefaultTransport.(*http.Transport)` is asserted when the package initialises. Nothing in `internal` or `cmd` reassigns `http.DefaultTransport`, so the assertion cannot panic. An `*http.Client` is safe to share across concurrent `Dependencies` calls.
- **Callers.** `endedLease` gained a `missing` field and its `Answer` now has a value receiver. `farmroute_integration_linux_test.go` uses keyed literals and embeds it in `scriptedLease`, which overrides `Answer`, so it still compiles and behaves the same. That file has no build tag and is covered by the fixer's `go vet ./internal/gatecli`.

Throwaway repositories created: none.

Tool calls:
1. Searched `internal/gatecli` for other users of `endedLease` and `stalledTree`, and `internal`/`cmd` for reassignments of `http.DefaultTransport`. My context held only farmattempt_test.go, so callers elsewhere in the package and replacements of the transport were unknown.
2. Read lines 1–50 of `internal/gatecli/farmroute_integration_linux_test.go`, to see how `scriptedLease` embeds `endedLease` and whether its `Answer` override still holds. That file was not in my context.
