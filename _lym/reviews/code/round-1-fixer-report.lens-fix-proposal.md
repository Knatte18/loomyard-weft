```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as written (F2, F3, F4, and the parts of F1 kept as proposed).

no findings

- **F2:** `next()` runs on the test's own goroutine, so `t.Fatal` is valid there. The existing connection cleanup ends `mux.Serve`.
- **F3:** when the bound is broken, the reading goroutine is freed by the cleanup's `Close` and ends in the recorder's `Fatalf`, which never touches the finished `t`.
- **F4:** a connection held past a minute was already closed by the old read deadline, so the added write deadline changes nothing for a healthy run. The new doc sentence matches the behaviour.

Tool calls made: none. I created no throwaway repository.
