```yaml
lens: fix-proposal
outcome: reported
```

I checked the reviewer's proposals the fix carried out as written (F1, F2, F5–F9, F11–F15) and found 1 BLOCKING, 2 MEDIUM and 1 LOW.

**Findings**

1. **BLOCKING:** D3's farm results file can't fit in a farm frame.
   - Text: "`farmwire.RunResult` gains the file's content, which the farm sends back when the file is at most 32 MiB", plus the D3 acceptance row "over 32 MiB has no verdict" and the support-log Round 1 F1 line.
   - Problem: a farm frame body is capped far below 32 MiB.
   - Evidence: `internal/farmwire/conn.go:20` has `const MaxFrameBytes = 64 &lt;&lt; 10`, and `conn.go:147-148` refuses any larger body. A `RunResult` that carries the JUnit content inside its JSON can't be sent once the file nears 64 KiB. Its JSON encoding and the other fields shrink that further. A JUnit file for a few hundred tests passes that size, so the result send fails instead of producing a verdict. The proposal's "bound on the file's size" needs either a transfer that spans frames or a bound below the frame cap.

2. **MEDIUM:** D7's marker rule counts transitive dependencies of excluded packages as needed.
   - Text: "The farm's install needs a package version unless the `marker` of every dependency edge that reaches it is false on the farm".
   - Problem: the rule judges each edge alone, not reachability from the project.
   - Case: a Windows-only package A is reached by an edge marked `sys_platform == 'win32'`, and A depends on B through an edge with no marker. A is left out. B's only reaching edge, A→B, has no marker, so it counts as true and B counts as needed. B's wheels are Windows-only or sdist-only, so the run stays local. That is the same false keep-local F6 set out to remove.
   - Fix direction: a version is needed when it is reachable from the project's own package over edges whose markers are true.
   - Evidence: the recorded lock shows `marker` only on the edge's own requirement, e.g. `{ name = "colorama", marker = "sys_platform == 'win32'" }`; nothing combines markers along the path.

3. **MEDIUM:** D6 now resolves the toolchain in the anchor path, but states no bound for a worktree on a different Python.
   - Text: "The listener resolves the toolchain once, at its start, in the anchor path…".
   - Case: the anchor's `.venv` or `.python-version` gives cp312, while a task worktree bumped `.python-version` and its `.venv` is cp313. The farm gets a cp312 toolchain and filters wheels for cp312, so farm runs test on 3.12 while local runs use 3.13. Nothing in D6 says this happens or keeps such a run local.
   - Evidence: `internal/gatecli/farm.go:139-144` calls `CallerToolchain(ctx, language, location.AnchorPath())` once, and `farm.go:154` resolves the extra toolchains in the anchor path too.

4. **LOW:** D7 treats the implementation markers as unknown.
   - Text: "counts a term of any other name as true".
   - Problem: `implementation_name` and `platform_python_implementation` are fixed by the toolchain (CPython), yet they count as true.
   - Case: a PyPy-only edge such as `platform_python_implementation == 'PyPy'` or `implementation_name != 'cpython'` makes its package needed. Its pp-tagged wheels fail the tag filter, so the run stays local.
   - Fix direction: evaluate these two terms as CPython.

**Checked and holding**
- F14: kept builds are copied out per run (`internal/farmserve/buildstore.go:26`), so a second run of the same call does run from another directory.
- F2: with `--continue-on-collection-errors`, a collection error counts as a failed test and exits 1, as D4 now states.
- F5, F9, F11, F12, F13, F15: no breaking case found.

**Calls made (1 Bash call):**
- Grepped `internal/farmwire` and `internal/farmlisten` for a frame size cap, `internal/farmserve` for how a kept build reaches a run, and `internal/gatecli/farm.go` for where extra toolchains resolve. My context lacked the farm wire's frame limit, the farm server's kept-build handling, and the extra-toolchain resolution path.

No throwaway repositories created.
