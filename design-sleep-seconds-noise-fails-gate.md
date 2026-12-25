# Gate fails a package on sampled sleep seconds that vary run to run on the same tree

`sleep-seconds-noise-fails-gate` · Note · bug, gate

Imported from [issue #548](https://github.com/Knatte18/loomyard/issues/548).

The gate failed a package on its sampled sleep seconds although every test passed, and the same tree measures on both sides of the allowance.

From the friction note:

> The gate failed on `internal/pairteardown` for 4 sampled sleep seconds against 3 allowed, with all tests passing.
> The same tree later measured 2 and 0 as well as 4, so the figure sits on the allowance and varies between runs.
> I raised the package's cost baseline to get past it, which I now think was a reaction to sampling noise more than to a real rise.

This is abnormal because a verdict on an unchanged tree depends on sampling noise,
and the way past it, `lym gate baseline raise`, records a rise that may not exist and loosens the budget for later changes.

What to do: make the sleep-seconds finding tolerate the sampling spread,
for example with a wider allowance near small baselines, or by failing only when repeated measurements all exceed it.

Provenance: cut-teardown-tests/burler-code-r1.md
