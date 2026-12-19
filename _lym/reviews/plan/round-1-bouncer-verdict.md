---
verdict: CONTINUE
rationale: "Round 1 carries BLOCKING findings F1 (parallel steps over process-global state) and F9 (PATTERN-research-preamble, relabelled LOW to BLOCKING) and gating design findings F3, F6 and F7 at MEDIUM. Focus departures 1-3 rejected and 4 ratified only as to the fixtures it drove."
---

# Round 1 judge pass

The round has not converged.

## Gating findings

- F1 (BLOCKING, design): card 19 plans `t.Parallel` for steps that set process-global state.
- F3, F6, F7 (MEDIUM, design): card 22 carries a research step, card 18 leaves the wiring order open, and card 20 leaves the config-refusal cases to the run.
- F9: relabelled from LOW to BLOCKING. Its own entry says card 21 breaks `PATTERN-research-preamble`, which `PATTERN.md` lists, and a cited violation of a listed entry is not held below BLOCKING. Its class stays `consistency`.

No other finding is relabelled. F2, F4, F5, F8, F10, F11, F12 and F13 keep the reviewer's labels.

## Focus departures

1. Cards 2-10, functions read branch by branch: **rejected**. Confirming that the functions exist does not settle whether reads, order, error handling and refusal words are kept. It is carried into the round 2 focus.
2. Cards 2-10, table rows against the named tests: **rejected**. It was not driven at all. It is carried into the round 2 focus.
3. Cards 15 and 21, every test file of both packages: **rejected** as to the unread files. The part on how the deletion rule applies is settled by the parent's recorded decision, as the review's Rejected section says. The rest is carried into the round 2 focus.
4. Fixture builders, fakes and tier0 git reads across cards 11-22: **ratified** for the CLI's host-reset, verify and pre-run fixtures and the engine's tier0 git reads. The remaining engine fixture builders are carried into the round 2 focus.
