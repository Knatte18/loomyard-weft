# lym gate test: [Explicit] test cannot be selected under a tier filter

`gate-explicit-under-tier-filter` · Note · bug, gate, dotnet

Imported from [issue #332](https://github.com/Knatte18/loomyard/issues/332).

A measurement class marked `[Explicit]` is skipped when run through `lym gate test --tier tier2`.
The tier's own `TestCategory` filter is ANDed with the name filter, so NUnit does not treat the run as selecting the explicit class alone.
The first gate run reported that no test ran; the measurement ran only after the agent dropped `[Explicit]` from the class.

This is abnormal because the repository's pattern for a measurement harness is an `[Explicit]` class, and the gate gives no way to run one: the run silently selects nothing.
Suggested fix: let `lym gate test` run a name-filtered explicit test without the tier's category filter, or report that the filter excluded an explicit test instead of a bare "no test ran".

Provenance: task bound-downward-stand-loops, note Darn-Write.md.