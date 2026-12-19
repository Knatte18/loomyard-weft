verdict: fixed

## Parent changes

## Fixes

No commit: no test failed.
The landing gate at 0eb88bb7a stopped before any test ran, because the farm on septim runs lym build 78a670ff7418 and this hub runs 8595ce832a1f.
`lym gate test --gate finalize --host local` on this machine, over the same tree, passed.
tier2 had 46279 passed, 0 failed and 61 skipped, and tier4 had 1 passed, 0 failed and 3 skipped.
tier2 skipped two tests because cargo is not on PATH here, so that pass is not carried.
The re-check needs a gate host that takes this hub's runs: this machine, or the farm once it runs this hub's build.
