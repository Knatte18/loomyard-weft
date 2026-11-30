---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The premise holds, but `lym config gate --set` is refused from this session: \"a hub-wide config write is refused from the task session ly:gate-test-parallel-12:code-burler-fix; way forward: the operator or the hub orch runs the write from the prime worktree\". tier2 is still unchanged in the hub's gate config. The report and summary were rewritten for both tiers, with the summary saying tier2 is not set yet."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed table row `<the 10 packages with tier2 tests>` misstates the calls made: the implementer session's transcript shows both tier2 commands named 13 packages. The row says 13 packages, and the text below says which 10 ran and why the other three have no tier2 test."
  - id: F6
    disposition: fixed-differently
    reason: "The failure is named as proposed, but with another reason it is not load: the run log shows an assertion that a help text was over its length cap (`lym gate test: Long is 2114 bytes; the cap is 2000`). That is stronger evidence than the 0.00 s duration, which is the parent test's own time."
  - id: F7
    disposition: fixed
---

# Fixer report — code round 1

## Action needed from the parent (F1)

Run this from the prime worktree, then confirm with `lym config gate --print`:

```
lym config gate --set 'tiers.tier2.env.GOFLAGS=-trimpath -p={parallel} -parallel=12'
```

The decision record asks for it, since no measured run failed.
Once it is run, the tier2 "not set yet" bullet in `_lym/landing/summary.md` is stale and should say it is set.

## What changed

- **F1** (partly): `docs/research/speed/gate-test-parallel-2026-11-30.md` says both tiers take the flag in `## Answer in brief` and `## Change`.
  `_lym/landing/summary.md` names both tiers in its title and first paragraph,
  and replaces the "tier2 keeps its flags" design decision.
  The earlier commit message was not amended; commit `9e2ebf813` states that both tiers take the flag.
- **F2, F4:** row 7 of the load table reads `tier1 89 s`, only run 1 is named as alone,
  and the sentence on runs 2 and 3 holds for both.
- **F3:** the report and summary say the runs without the flag are the study's own and name the set-up differences.
  Commit `9e2ebf813` states them too.
- **F5:** the package count and the string-fixture sites are corrected.
- **F6:** the one failed run beside a measured run is named below the load table.
- **F7:** `docs/research/README.md` lists the report.

Commits: `9e2ebf813` (F1 to F6), `1cdb21202` (F7), and one more for the self-check's F5 correction.

Checks: `lym loom validate-description` passed.
`lym gate test --tier 0 ./cmd/lym` passed (448 passed, 14 skipped) before the first commit;
it was not rerun after the later one-paragraph report edit.
No test was added or changed, so there was nothing to red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (the Method row may misstate the arguments passed): fixed with the F5 correction;
  the transcript shows 13 packages were named.
- fix-proposal, LOW (`internal/impactset/guards_test.go:140` also quotes the call): fixed as part of the same edit,
  by wording the three sites as examples.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred with reason

- **F1, the tier2 config write:** refused from a task session; the operator or the hub orch runs it from the prime.
  See "Action needed from the parent".

## Rulings

None.
