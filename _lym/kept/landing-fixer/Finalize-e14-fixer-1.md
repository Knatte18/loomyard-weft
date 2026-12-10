verdict: fixed

## Parent changes

## Fixes

- 616bb03fc fixes TestSmokeAttach/WarmAttachSurvivesAConfigErrorButColdStillRefuses: the bad mouse value went into the prime's weft config file, which the prime no longer loads, so the cold attach booted and failed on the terminal handover with no envelope; the helper now seeds the reed config in the Bolt checkout.
- 5d0eb3ab9 fixes TestCleanupVerb_RefusesOutsideThePrimeThenListsAndThenRemovesEverySeededLeftover: the one-day trace bound went into the prime's weft logger config, which the prime no longer loads, so the logs segment kept the seeded trace group; the test now seeds and pushes the logger config in the Bolt checkout before its board steps.
