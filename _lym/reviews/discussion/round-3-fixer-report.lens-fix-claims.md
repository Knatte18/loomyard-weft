```yaml
lens: fix-claims
outcome: reported
```

I checked the fix's claims in D1 and D6 against the code. No findings.

- **"go adds the time before `t.Parallel` to the test's duration (go1.26.8 `src/testing/testing.go`, `func (t *T) Parallel`)"**: this holds. `func (t *T) Parallel` is at `testing.go:1758`, and `t.duration += highPrecisionTimeSince(t.start)` at `:1780` follows the comment "Record the elapsed time thus far".
- **"`internal/hubforge` builds a registration's template inside its first caller (`templateFor`)"**: this holds. `templateFor` holds `slot.mu`, calls `buildTemplate` and waits on `<-done` (`internal/hubforge/template.go:156-191`). The build therefore runs on the caller's clock.
- **"The pre-Parallel setups of the other parallel tests run before the parallel tests are released"**: this holds. A paused test appends itself to `t.parent.sub` (`testing.go:1783`) and blocks on `<-t.parent.barrier` (`:1803`). The barrier opens only after the parent's function returns, so every top-level test's pre-Parallel part runs in sequence before the release.
- **"fall in neither bound"**: this holds. Each of those setups is on its own test's line, not on the longest parallel test's line or in the serial sum, so the package wall figure is left to D1's measurement.
- **"A split flow's alone figure still holds its registration's build, since the first copier builds it"**: this holds. With `-run` selecting one test, that test is the first copier, and `templateFor` builds in it.
- **"shrinks its registration instead of splitting"** is a prescription, not a claim about the code, so it is outside this lens.

I created no throwaway repository.

Tool calls:
1. I grepped go1.26.8 `src/testing/testing.go` for `Parallel` and the barrier and release lines. My context held only the `:1778-1782` span, not the function name or the barrier wait.
