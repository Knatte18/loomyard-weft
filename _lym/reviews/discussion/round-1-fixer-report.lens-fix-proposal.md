```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens. I challenged each review proposal the fixer carried out as proposed.

Proposals challenged: F1, F2, F3, F4, F5, F6, F7, F8, F9.
- F3 and F8: I found no case where the proposed change is wrong.
- F2 and F5: no case either.
- F9: no case. The chmod `permkit.Chmod` makes is undone by `tb.Cleanup`, and the step comes last in the lone-landing flow's list.
- F1, F4, F6 and F7: findings below.

**MEDIUM — D6, "goes in one serial test per family" (F1 proposal)**
- Summary: putting every `t.Setenv` step of a family into one serial test adds their times together in that one test. The 1 s per-test bound can then fail even where each of today's separate serial tests passes it.
- Concrete case: the hub events and notices serial test would hold the steps of three tests that already run serially:
  - `hubevents_integration_test.go:54-55`
  - `notifystamp_integration_test.go:134-135`
  - `prreview_mail_integration_test.go:74-75`
- `prreview_mail_integration_test.go:1-4` says that test drives a real creel daemon, real reed on a recorded tmux, and a gate running a failing command. That step alone is unlikely to fit in 1 s, and adding two more tests' steps makes the bound harder still.
- The package-time cost of serial steps is the same either way, so folding them buys nothing and only tightens the per-test bound.
- Possible change: one serial test per env-var step or hub shape, rather than per family. Or state that the 1 s bound applies to each serial step and not to the folded test.

**LOW — Acceptance criteria, D2, D3, D4 bullet, "each of D2's four critical effect kinds is a named step of a kept flow" (F4 proposal)**
- Summary: one of the four kinds, a landing held back from a push behind origin, is now held by a D5 step. The bullet's labels name only D2, D3 and D4.
- Evidence: D5's stay list now names `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`, at `parentpush_integration_test.go:699`.
- A reader of the bullet sees D4's flows as its scope and does not look in D5 for that step.

**LOW — D7 and its acceptance bullet, "no tier1 or tier2 hub is seeded with stencils outside the per-binary cache" (F6 proposal)**
- Summary: the narrowed criterion still reaches more hubs than the queue hub, but D7 names only the queue hub's seed as "what this replaces".
- Hub seeds by direct `stencilkit.SeedInto` that the criterion now covers:
  - `autonomy_integration_test.go:96`
  - `wiring_publish_integration_test.go:193`
  - `landlocally_integration_test.go:153`
  - `integration_driverbootstrap_test.go:157`, which is tier2
- Task 3 inherits replacing these seeds without D7 saying so.

**LOW — D1, "a call whose load is far above the others' is made again" (F7 proposal)**
- Summary: the guard has no threshold and compares calls only with each other.
- Concrete case: another hub's gate run overlaps all three calls. Their load averages then look alike, no call reads "far above the others'", and all three loaded calls count.
- A fixed limit, or a comparison with an idle baseline, would catch this case.

Tool calls I made (my context lacked each):
1. `permkit.Chmod`'s cleanup, `finalize_queue_integration_test.go:1120-1140`, and the tiers of the stencil-seeding tests: to test the F9 and F6 cases.
2. The source of `permkit.Chmod` and the seed in `smoke_attachprobe_test.go`: to confirm the chmod is restored and whether that smoke test builds a hub.
3. The `tiergate.Require`, `t.Setenv` and `t.Parallel` lines in D6's env-var files: to build the F1 case.

I created no throwaway repositories.
