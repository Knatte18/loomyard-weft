# Card gates run no tier2, so a card's tier2 test passes its gate unrun

`card-gate-tier2-unrun` · Note · enhancement, gate, webster

Imported from [issue #459](https://github.com/Knatte18/loomyard/issues/459).

**What happened.** "The card gates also run no tier2, so card 17's test needed a separate `--tier 2 --host local` run."

**Why it is abnormal.** A card whose own test is tier2 passes its card gate without that test ever running, unless the agent thinks to run it separately.

**What to do.** Have the card gate run the tier2 tests a card adds or changes, or report that they were not run.

Provenance: tent-git-host-runs/weaver-13-broker-run-host-kinds-a1.md
