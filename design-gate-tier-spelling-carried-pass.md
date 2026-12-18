# lym gate test refuses --tier tier2 and a repeat call carries the earlier pass

`gate-tier-spelling-carried-pass` · Note · bug, gate

Imported from [issue #494](https://github.com/Knatte18/loomyard/issues/494).

What happened: the costkit-kernel-counts agent wrote: "`lym gate test --tier tier2` was refused (it wants `--tier 2`), and a repeat call carried the earlier pass until `--no-carry` was added."
It also reported a long chain of single gate calls with temporary debug logging while diagnosing a failure.

Why abnormal: tier names appear as "tier1" and "tier0" in gate output, so `--tier tier2` is the natural spelling and its refusal costs a call.
A repeat call that reuses a carried pass hides the effect of the debug logging the agent had just added, so the call did not test what the agent meant it to.

What to do: accept the `tierN` spelling the gate prints, or have the refusal name the accepted form; make the output of a carried pass state plainly that it was carried, and name `--no-carry` there.

Provenance: costkit-kernel-counts/Darn-Write.md