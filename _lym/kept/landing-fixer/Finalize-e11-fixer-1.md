verdict: fixed

## Parent changes

## Fixes

No commit: the failure the landing gate recorded does not come from the branch and does not reproduce.
The tier2 failure was `internal/planglyph` killed by the memory guard at 4106 MB, 3607 MB of it in 42 `compile` processes its `packages.Load` started over a cold build cache.
The branch touches no planglyph file and reaches it only through two added constants in `internal/lymdirs`.
Re-run alone on septim, `lym gate test --tier 2 --host farm ./internal/planglyph` passed 772 of 772 in 2.7s.
A full re-run of `lym gate test --gate finalize` passed planglyph and failed one other subtest, `TestHubCatchUpFlow_PushesTheScopeAndHandsOwedPushesToThePusher/.../An_unreachable_prime_origin_hands_the_prime_to_the_pusher_and_still_pushes_the_pair` in `internal/battencli` (started = ["" "alpha"]; want the prime alone).
That subtest passed in the first landing run, battencli imports neither `internal/testcover` nor `cmd/testtiming`, and `lym gate test --tier 2 --host farm ./internal/battencli` then passed 1323 of 1323.
Both failures are intermittent and outside the branch; the battencli subtest's flake is worth a task of its own.
