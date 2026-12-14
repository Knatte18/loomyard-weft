# Farm gate passes while tests skip for missing host capabilities

`farm-gate-skips-pass` · Note · bug, farm, gate

Imported from [issue #458](https://github.com/Knatte18/loomyard/issues/458).

**What happened.** Tests a task turned on do not run on the farm host, and the gate still passes.

- "The farm machine also lacks the Landlock ABI, so the host git tests this task turns on skip there without failing the run."
- A card's tier2 test needed `--tier 2 --host local`, because "on the farm host it skips, because tenter cannot write its approval store there."

**Why it is abnormal.** A green farm gate reads as the tests having passed when they never ran.

**What to do.** Have the farm gate report or fail on tests skipped for a missing host capability, or route packages that need Landlock or a writable tenter approval store to a host that has them.

Provenance: tent-git-host-runs/burler-code-r1.md, tent-git-host-runs/weaver-13-broker-run-host-kinds-a1.md
