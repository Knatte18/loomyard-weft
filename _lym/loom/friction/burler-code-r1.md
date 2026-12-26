# Fixing code review round 1 of the one-named-tier3-test change

F1's proposed fix set the whole scope in `runTest`.
A run agent's capped call reaches `runTest` in the detached runner, which gets no strand name, so the fix did nothing there.
Only the tier1 flow that drives a real gate process showed it;
a review that proposes behaviour keyed on the run agent should say whether it runs in the front or in the runner.
