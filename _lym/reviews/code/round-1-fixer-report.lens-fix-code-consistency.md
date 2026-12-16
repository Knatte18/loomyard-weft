```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 doc fix (`claudeengine/doc.go:498-499`) agrees with its surroundings and covers its set.

Set left unchecked: none. For F1, I searched `internal`, `cmd`, `docs` and `contracts` non-test sources for the holder rule and the PID-namespace rule.

no findings

- The two added lines agree with `liveHolder`, `checkResumable` and `sessionHolder` in `resume.go`, which look the entry's pid up with no namespace filter.
- They also agree with the prober passage just below (`doc.go:504-507`) and with `prober.go`.
- "can read as held by no process" is accurate, because an unreadable start time on a coinciding pid would still read as held.

Outside this fix, noted only:
- `sessionProjectDir` in `transcriptread.go` is a third reader that looks registry pids up through `registryHoldsLiveEntry`. Its comment, "A running session has a live entry in the sessions registry of that directory alone", does not hold for a confined session read from outside, though it falls back to the resolved or newest transcript. The package doc passage changed here does not describe that reader.
- The "two processes never drive one session" wording in `resume.go` and `relaunch.go:17` carries the same gap, which predates the diff and which the review scoped out.

Tool calls:
1. Grep for the holder and namespace wording across the sources: my context held only the `claudeengine` files.
2. Read `transcriptread.go:165-210` and grepped `doc.go` for registry wording: my context did not show `registryHoldsLiveEntry`'s caller.

I created no throwaway repositories.
