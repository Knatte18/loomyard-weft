# Support log — hubforge-pair-templates

## Interview

### Turn 1 — exploration

The session ran autonomously, with no advisors.
Four sonnet subagents explored at once:
hubforge's template and copy mechanics,
the hubforge use of `fabricengine`, `battencli`, `boardengine` and `pairteardown`,
the hubforge use of `fabriccli`, `beamcli` and `landingshed`,
and the study, `package_costs` and the stored baselines.

Findings the design rests on:

- `hubforge.Registration` already builds pairs under fixed slugs once per binary on a base shape, and `CopyRegistered` relocates the template by a textual rewrite of the template root, then amends and force-pushes the board to fold the relocated `.lym-warp` binding.
- The base shape is always a two-origin clone; `NewOneRepoHub` and `CloneSecond` clone per test, outside any template.
- The board check of a template build reads `refs/heads/<branch>` in the records bare, which a one-repository hub does not use for its board.
- `battencli` and `loomcli` already use registrations; the other five packages copy a bare hub and add pairs per test.
- Dominant shapes: a `.` hub with one pair (every package), a beam pair with a skipped push (`beamcli`, `battencli`, `fabriccli`, `pairteardown`), a beam with a child (`beamcli`, `battencli`), `task` plus `parent` (`landingshed`).
- One-repository and second-clone builds are mostly one-offs: 16 call sites of `NewOneRepoHub` and `CloneSecond` together across the repository; `fabricengine` reaches its one-repository hubs through one helper used by several tests.
- Stored tier 2 `git_calls` baselines on 2026-12-18: `fabricengine` 13,161, `pairteardown` 6,628, `battencli` 13,199, `beamcli` 4,742, `boardengine` 7,111, `landingshed` 3,604, `fabriccli` 6,057. The study's per-package pair-build column: 5,076, 3,168, 3,030, 2,889, 2,753, 1,638 and 1,274 in the same order as D7's table.
- `fabricengine` and `loomcli` hold a builder cap that counts call sites in source.

### Turn 2 — design, auto-picked

Each question of the entry's "What Discussion settles" was settled by an auto-pick (see the question ledger):
grouping by start hub with a two-copy floor (D4);
declaration through the existing registration plus a one-repository base and a second clone (D1 to D3; the second clone was dropped in review round 1);
a private copy for every test that writes (D5);
four parts, heaviest first (D6);
targets at about 40 percent of the study's pair-build column, against the merge-base baseline (D7).

### Turn 3 — lens review

Six forks reviewed the record; every fork returned a report.

- interactions 1 (D2 × D3, one-repository base with a second clone): fixed; D3 now names the one-URL clone and has every step follow the board's own upstream on a one-repository base.
- interactions 2, existing-paths 1, bound-breaker 5, walkthrough 2 (shape name collides with the two-origin shape's key): fixed; D2 makes the mark part of the shape's name and slot key, and the closed-set shape is dropped.
- interactions 3 (D8 cap may be pushed over by new sites): fixed; D8 now folds calls into helpers rather than raise the cap.
- interactions 4 (D2's fold may cost every package's copies more): fixed; D2 bounds the two-origin copy path to today's commands, and a criterion measures `battencli` before and after part 1.
- interactions 5 (criterion reaches registrations this task does not add): fixed; the criterion names registrations this task adds.
- existing-paths 2, walkthrough 1 (second clone's board push breaks the check or is dropped by the fold): fixed; D3 brings the first board to the tip after the second clone and checks both boards, so the fold keeps every commit.
- existing-paths 3, bound-breaker 1, walkthrough 3, board-scope side note (no merge-base baseline exists on disk): fixed; D7 takes the before figure from an uncached tier 2 run of the merge base in the part's own run, with its `measured` time as proof the run reached the tests.
- existing-paths 4 (`CloneSecond` inside a build fails): fixed as a bound of D3.
- existing-paths 5 (template must store both hubs): no change; D3 already hands back both hubs and registers both teardowns.
- bound-breaker 2 (same as interactions 1): fixed with it.
- bound-breaker 3, leanness 2 (the 16-site count is wrong and stale): fixed; cut from D2, corrected in Turn 1.
- bound-breaker 4 (the fold's push would force the board onto origin's code branch on a one-repository copy): fixed; pinned as a Constraint fact.
- walkthrough 4 (which origin a one-repository template copies): fixed; D2 names a copy of the code bare.
- leanness 1 (stored baselines snapshot in Constraints): fixed; moved to Turn 1, the tier 0 to 2 fact kept.
- leanness 3 (loomcli open risk is a bound): fixed; stated once in D1, the risk line dropped.
- leanness 4 (open risk repeating D7): fixed; cut.
- leanness 5 (auto-mode bullet pointing at the support log): fixed; cut.
- leanness 6 (plan-writer note pointing at support-log counts): fixed; rewritten as reading each test before grouping.
- leanness 7 (D7's study column is justification): fixed; the column is cut and the rationale keeps the derivation.
- leanness 8 (closed-set one-repository shape has no counted users): fixed; dropped, a registration covers it.
- board-scope: no finding.

## Rejected alternatives

- **A new pair-spec type in `hubforge.Shape`, carrying options per pair.** Rejected: a build function calling `AddPairWith` already expresses every option, and changing the pair list's type breaks every existing caller.
- **Package-agnostic standard registrations exported from hubforge**, such as a "`.` plus one pair `task`" template for all. Rejected: the packages' slugs and options differ, and `PATTERN-test-isolation` keeps a one-package fixture in that package.
- **A shared, read-only form of registered templates.** Rejected: nearly every pair-using test writes, including any lym verb run, so a shared form would save little and risk poisoning.
- **Templates for every one-off one-repository or second-clone hub.** Rejected: a template one test copies costs its build plus a copy, which saves nothing.
- **Folding each board of a second-clone copy by its own amend and force-push.** Rejected: both boards push to one branch of one records bare, so the second force-push would leave the first board off its upstream.
- **A one-repository shape in the closed `Shapes` set.** Rejected in the lens review: no package was counted that shares a bare one-repository hub across two tests, and a registration on a one-repository base covers `fabricengine`'s helper.
- **The stored baseline as the before figure.** Rejected in the lens review: the baselines file is one rolling machine cache with no per-commit value, lowered by every landing.
- **One run over all seven packages.** Rejected: too large to review as one change, and the hubforge changes should prove out on one package before five others depend on them.
- **Targets in wall seconds.** Rejected by the entry and `PATTERN-test-speed`.

## Review rounds

### Round 1

- F1 (BLOCKING): fixed; D9 and D6 have parts 1 to 3 each update the study's outcome at `status: open`, and part 4 set `acted-on`.
- F2: fixed; D3 now keeps second clones built per test, since none of the five second-clone sites has a second copier.
- F3: resolved by F2; no copy of a second clone remains.
- F4, F5, F6: fixed; D7 names `--no-carry`, takes both runs on one base, sends a catch-up between them to the parent and bounds a missed target.
- F7: fixed; the push-refspec fact carries its observed result, and the D1, D2 criterion pins origin's `refs/heads/main`.
- F8: fixed; D2 says a registration's `Key` keys its slot.
- F9: fixed; D8's rationale states that registrations add call sites in `internal/fabricengine`.
- F10: fixed; D6 names the record as the splitter and gives part 4's reason.

### Round 3

- F4 (BLOCKING): fixed; D9 has every part keep the outcome items another change wrote, rewording only a clause that states the template recommendation open, so the `git-lookups-in-process` item stands after part 4.
- F5 (BLOCKING): fixed; the D2 criterion is a review of the two-origin build and copy paths, and D7's sleep bar allows `gateslot.SleepSlack`.
- F3 (LOW): fixed; D7's census counts only per-test builds through production verbs.

## Question ledger

- Q1 (auto-pick, resolved): How are tests grouped? By the start hub's pairs, options, anchor and hub kind, a registration only when two tests or rows copy it (D4). Reason: the study's loomcli figures show a single-copy template saves nothing.
- Q2 (auto-pick, resolved): How does a template declare pairs and options? Base pairs for plain pairs, the build function for pairs with options, no new type (D1). Reason: smallest change to a mechanism two packages already use.
- Q3 (auto-pick, resolved): How do one-repository hubs and second clones become templates? A one-repository mark on the base shape, with the board check and fold following the board's own upstream (D2); second clones stay built per test, since none has two copiers (D3, changed in review round 1). Reason: the entry names both hub kinds; the existing check and fold do not fit a one-repository hub as they stand.
- Q4 (auto-pick, resolved): How does a test that changes a pair get its own? Every writer takes its own copy; no shared form for registrations (D5).
- Q5 (auto-pick, resolved): Order and steps? Four parts: hubforge plus `fabricengine`; `pairteardown` plus `landingshed`; `battencli` plus `beamcli`; `boardengine` plus `fabriccli` plus the study's preamble (D6). Reason: heaviest first, shared shapes together.
- Q6 (auto-pick, resolved): Targets? About 40 percent of each package's per-test pair-build column, as a fall in tier 2 `git_calls` between two `--no-carry` runs on one base, processes falling at least as much, sleep rising by no more than its sampling allowance (D7, changed in review rounds 1 and 3). Reason: below the study's ceiling with margin for shapes that turn out unshared.
- Q7 (auto-pick, resolved): When is the study marked acted-on? Not by this task; part 4 states the template recommendation done and keeps the study open; parts 1 to 3 each update its outcome at `status: open`, and every part keeps the outcome items another change wrote (D9, changed in review rounds 1 to 3).
- Q8 (auto-pick, resolved): Should a default-branch option join templates? No; the six counted one-repository calls with literal options pass none (D2 bound).
