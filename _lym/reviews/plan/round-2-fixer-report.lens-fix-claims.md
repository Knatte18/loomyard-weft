```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the changes to cards 10, 11 and the overview.

1. **MEDIUM** — card 11 step 4: "`TestClockTicksFromAuxvReadsHostVector` is one: the `DeclaredRate` row of `TestClockTicksFromAuxv` holds its rule".
   - The row does not hold the whole rule. It feeds a literal vector `{17, 250}` to `clockTicksFromAuxv`.
   - The deleted test proves that this host's real auxiliary vector (`unix.Auxv()`) holds a positive key-17 entry that the function picks up. Its file header calls this "the Linux wiring of the clock tick rate".
   - No row asserts that host fact, so the deletion drops it. This also goes against the acceptance criterion "Every rule a deleted test proved has a table row or a kept flow subtest".

2. **MEDIUM** — same sentence: "it cannot move, since `unix.Auxv` compiles on Linux alone" is false.
   - `golang.org/x/sys@v0.45.0/unix/auxv.go` is built for `aix || darwin || dragonfly || freebsd || linux || netbsd || openbsd || solaris || zos`.
   - The conclusion still holds for another reason: the `unix` package does not build on Windows, and the family file carries no build constraint.

The other added claims hold:
- **Card 10:** the three serial-companion tests, the probe swap and the doc-comment state list are correct.
- **Card 11, pure-table definition:** `planReconcile`, `planOwnWindowPlacement`, `planResumeLaunches` and `classifyIfAbsent` showed no log, clock, file or tmux call in a pattern search of their bodies, so the named examples fit it.
- **Card 11, moves and strings:** `slacktoggle_test.go` is the only untagged non-integration file above tier0, and the `server_test.go` row string is as described.

Tool calls (no throwaway repositories created):
- The `x/sys` `Auxv` build tags, the `testmain` and `permkit` headers, and the `syscall` and `x/sys` imports in the test files. My context did not show which platforms the moved code compiles on.
- `lifecycle.go` around line 391 and the bodies of the four example functions. My context did not show them.
