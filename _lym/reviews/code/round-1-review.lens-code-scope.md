```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the goal points of the decision record and its Added-after-Discussion entry.

**Decisions**
- G1 (Goal, Idea): add `-parallel=12` to the tier1 and tier2 commands in the hub's gate config.
- G2 (Goal, Idea): check first for flaky tests, for tier2 on its own, and for the effect on runs beside it.
- A1 (Added after Discussion, parent, "Measurement calls and who applies the config"):
  - make the 7 calls, recording slot wait, wall, per-package time and failures;
  - if no call shows a failure the flag causes, apply the flag to `tiers.tier1.env.GOFLAGS` and `tiers.tier2.env.GOFLAGS`, keep the existing flags, and name the change in the description;
  - land the report under `docs/research/speed/`;
  - state total CPU as an open risk.

**Per change**
- C1, the new report `docs/research/speed/gate-test-parallel-2026-11-30.md` (the diff's only hunk). It traces to A1's report clause and to G2's checks: the flake count, tier2 measured on its own, the load-beside table, and CPU listed as an open risk.
- The config edit sits outside the diff, in `_bolt` commit `97438ac6e0`. It traces to G1 and A1, but only for tier1.

**Per decision**
- G1: built for tier1 by the outside-diff config edit, which C1 describes. Not built for tier2; see F1.
- G2: built by C1.
- A1:
  - report clause: built by C1;
  - open-risk clause: built by C1 (Open risks, lines 97–99);
  - recording clause: built by C1's tables;
  - apply clause: built for tier1 only; see F1.

**Findings**

- **F1 — BLOCKING, scope.** Location: `docs/research/speed/gate-test-parallel-2026-11-30.md:18` and `:108-110`.
  - The flag was withheld from tier2 even though no run showed a failure. A1 allows withholding a tier only "if a call shows such a failure" (a failure the flag causes).
  - The report's own reason ("Its wall showed no gain") is a condition A1 does not give.
  - The summary presents it as the writer's own design decision ("tier2 keeps its flags"), not as a correction the parent recorded.
  - Evidence:
    - `_lym/discussion/decision-record.md:23` (the apply clause);
    - `lym config gate --print`, where tier2's `GOFLAGS` is still `-trimpath -p={parallel}`;
    - report line 15 (no failure in any of the seven runs);
    - `_lym/landing/summary.md`, "Design decisions".
  - Fix:
    1. Apply `-parallel=12` to `tiers.tier2.env.GOFLAGS` with `lym config gate --set`, keeping `-trimpath -p={parallel}`.
    2. Rewrite the report's tier2 brief (line 18) and its Change section (lines 103–110) to match.
    3. Update the summary's first paragraph and its "tier2 keeps its flags" bullet, and the commit message's "so only tier1 takes the flag".

Outside this lens: the report calls the tier2 set "the 13 packages whose tests call `tiergate.Require(t, 2)`" (line 35) and says 3 were "left out" (line 41). Those 3 packages hold the call only inside fixture strings. The 10 that ran therefore meet A1's "every package with tier2 tests". The wording is a correctness matter for another lens.

Tool calls: none.
