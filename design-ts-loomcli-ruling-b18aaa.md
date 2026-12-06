# Decision for ts-loomcli: Accept the measured after-figures (tier1 30.9 s and 49.3 s, tier2 53.2 s and 47.6 s) as the task's result; the missed 15 s tier1 and 30 s tier2 targets are an accepted gap and leave the fixer no work.

`ts-loomcli-ruling-b18aaa` · Note · enhancement

The arbiter of run ts-loomcli ruled finding F1 of round 2 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Accept the measured after-figures (tier1 30.9 s and 49.3 s, tier2 53.2 s and 47.6 s) as the task's result; the missed 15 s tier1 and 30 s tier2 targets are an accepted gap and leave the fixer no work.

Follow-up, which the run does not wait on: File the remaining internal/loomcli speed work toward 15 s at tier1 and 30 s at tier2 as a board note for a new task. The longest tests are now the sequential flows: TestParentPush_PlainRunsOnThePrime (about 40 s) and the finalize queue flows (21 to 37 s each, one pair and board push per phase), and the parent-push done-write scenarios spend 7 to 9 s in git remote retries. The same task can rule on the reed-session check of TestLoomResumeReconcilesThenRefusesWithoutLiveDriver, which stays loosened at tier1 with no measured cause.
