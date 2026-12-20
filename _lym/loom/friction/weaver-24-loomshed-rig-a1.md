# Running the loomshed card gates

The first card gate ran on the farm, was not done for two calls, and then failed with no test failure:
the farm listener drained mid-run for a binary replacement and the next run was refused for a build mismatch.
Every gate after that ran with `--host local`.

Card 24 says no tier1 git call is added, but `newCitationRepo` now takes the builder's commit on top of its own, so it makes more git calls than before.
