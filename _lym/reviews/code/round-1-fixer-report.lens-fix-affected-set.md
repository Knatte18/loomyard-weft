No findings.

Task: check that the fix for F1 and F2 covers every member of the sets it touches.

- F1, callers: `readHubBaseFile` has one caller (`configsync.go:546`), and it passes `opts.SeedDefaults`. `readTemplateBase` is now reached only from `readHubBaseFile`, and the new early return sits before it. No other call site needs the new parameter.
- F1, docs: no other file in `_lym/landing` or `docs` still claims that every seed-only module's template base is read, or that an unreadable `models.template-base` now fails the run.
- F2: the only CPU-profile or 82% hits under `docs` concern other packages and an unrelated study, so no twin of the removed paragraph was left behind.

Tool calls:
1. `grep -rn "readHubBaseFile\|readTemplateBase(" internal/`: lists every caller of the changed signature. The context held only the one call the review named.
2. `grep -rn "CPU profile\|82%\|template base of every seed-only\|now fails the run" _lym/landing docs`: looks for stale twins of the removed claims. The context showed only `summary.md`.

I created no throwaway repositories.
