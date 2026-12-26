# Test budget finding stops runs on packages whose tests they did not edit

`cpu-budget-noise-halts-run` · Note · bug, gate, farm

Imported from [issue #556](https://github.com/Knatte18/loomyard/issues/556).

Two runs halted `blocked` on a test budget finding for a package whose test and fixture files the change did not edit: one at `Code-Burler-Fix` (`internal/fabricengine`), one at `Finalize`, after merging `main` (`internal/reedengine`).

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/fabricengine; the change under test edits no test or fixture file of them; tier1 github.com/Knatte18/loomyard/internal/fabricengine rose past its cost baseline [...] CPU seconds 25.1, 1.3 past the 23.8 a baseline of 15.2 allows
```

The CPU figure for `internal/fabricengine` varies widely in the same run.
An earlier gate call measured this and passed it:

```
gate test: budget notice: tier1 github.com/Knatte18/loomyard/internal/fabricengine rose past its cost baseline on <peer>: CPU seconds 36.5, 12.7 past the 23.8 a baseline of 15.2 allows; its re-run came in within it, so it passes
```

This is abnormal because a CPU measurement that swings from within the allowance to far past it can stop a run over 1.3 seconds.
The run had also changed production code in that package, so noise is a likely cause and not a proven one.
The `internal/reedengine` note carries no figures.

What to do:

- Check how much the CPU measurement varies on the farm machine for unchanged code, and widen the allowance or judge on a steadier figure.
- Consider whether a CPU rise in a package with unedited tests should stop a run, or be reported and left to the baseline's owner.

Provenance: report-subdirectory-anchor/loom-halt.md, report-subdirectory-anchor/loom-halt-2.md, rewrite-trial-rest/loom-halt.md
