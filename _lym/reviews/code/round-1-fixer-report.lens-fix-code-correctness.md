Task: check the correctness of the code the fix changed (`followTaskHead`, the `gateWatched` branch and the new test helper and phases).

no findings

Traces run:
- **Lone leader whose locked merge moved its head.** `gateWatched` with members of length 1 and `watches` true calls `followTaskHead`. The entry is read and its `TaskHead` set to the merged head. `Join` keeps `JoinedAt` and the other fields from the read entry. It keeps no landed outcome here, because `actOnOutcome` already cleared a landed outcome whose commit the parent lacks. A failed outcome stays as before. `takeBatch`, `BuildLandingChain` and `landPrefix`'s `atEntryHead` then all see the merged head. The red-check output shows the phase failing with the call removed: a chain gate, then a second lone gate, and `mergelate` not landed.
- **Each failure in `followTaskHead`.** A failed `TaskHead`, `Read` or `Join` is logged and returns false. The mark is still written, naming the leader with no `TakesUntil`. A joining run then pre-verifies as before the change, and the gate runs unwatched. A missing entry also returns false. That case cannot be reached, since `takeBatch` found the entry under the same lock.
- **The new branch for other callers.** `watch` is non-nil only from `leadQueued`, under the lock. Chain gates have two or more members, and bisection and rebuild gates run with `watch` nil, so only the lone gate reaches the branch. `preVerify`'s gate runs with `watch` nil, because `landUnderLock` resets it on entry and clears it in its deferred function.
- **A lone gate that ends on its own.** The entry now names the merged head. Nothing later in that pass compares the entry head against the landing: the lone landing sets no landed outcome, and `keepOutOfBatches` writes the failed outcome at the current head.
- **`callJoiningWhileYoung`.** `started` does not exist during the gather wait's sleeps, so only the watch's polls after the stalled gate starts send the signal. A `Call` that ends first takes the `done` case and fails the phase instead of hanging. The red-check output shows the F2 phase failing with the `fz.join.joined` check removed: no completed gate, and the leader landed on the cancelled chain.

Tool calls: none. I created no throwaway repository.
