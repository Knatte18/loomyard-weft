# cmd/lym guards share one parse of the module and run in parallel

About 40 source guards in `cmd/lym` each walked and parsed the whole module again.
One package run parsed each production file about ten times and walked the tree 27 times.
Twenty of the guards ran serially, so the landing run of `cmd/lym` took about 20 s.

## What changes

- **`scankit` shares the module.**
  A walk over the module root reads each directory listing and each file once for the life of the test binary,
  and every such walk yields the same `File` values.
  `File.AST` keeps one parse per mode, safe for concurrent use,
  and the new `scankit.SharedMode` (comments kept, object resolution skipped) is the mode the guards share.
  A walk over any other base, such as a fixture tree in a temp directory, still reads afresh.
  `FileSet` now returns one file set that holds every parse of the file, so it is never nil.
- **The guards read it and run in parallel.**
  Every `cmd/lym` guard that walks the module calls `t.Parallel` and asks for `SharedMode`.
  Guards that parsed `f.Data` themselves (`agentmessaging`, `tolerantrecords`, the long-sleep check of `tierpurity`)
  now take the shared tree, and their detectors take a parsed file and its file set.
  `norecoverydeny` and `websterretiredsteps` walked with `filepath.WalkDir`; they now walk through `scankit`.
- **No guard's check changes.**
  The guards that asked for `ImportsOnly`, mode 0 or `SkipObjectResolution` now get a full parse that also keeps comments.
  None of them reads object resolution or comment nodes, so each finds what it found before.

## Design decisions

- The cache is keyed by mode rather than forcing one mode on every caller,
  so the guards outside `cmd/lym` keep their own modes untouched; only `cmd/lym` moved to `SharedMode`.
- The cached tree stays in memory until the binary exits.
  One guard (`llmtier`) already held the parsed form of every Go file of the module during its walk,
  so the peak is about one full parse, as before.
- `TestCrossCompileLinux` also calls `t.Parallel`.
  It reads no shared file, but it was the longest serial test at about 5 s, and it touches no process-wide state.
- A guard that meets an unparsable file now fails through `File.AST`, where `tolerantrecords` listed the parse error as a finding;
  the guard still fails.
- The study's preamble and index entry in `docs/research/` record the cmd/lym rank as built, with the figures below.

## Measurements

The landing run of `cmd/lym`'s tests, twice before and twice after, on one host, as `go test` reports the package time:

| Run | Package time | Wall |
|---|---|---|
| Before 1 | 19.4 s | 26.6 s |
| Before 2 | 21.5 s | 24.8 s |
| After 1 | 7.7 s | 15.8 s |
| After 2 | 9.0 s | 11.4 s |

The two runs before the change ran beside other test runs on the machine; the two after ran alone, so part of the gap is load.
`TestCrossCompileLinux` (4.9 to 5.9 s) now bounds the package time.

## Merge danger

**Door:** two-way
**Blast radius:** guards
