```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- **F1:** The static argv in the summary matches `buildCommand` (`main.go:161-172`). The dev stamp matches `main.go:81`. The "about 3 s slower cold" figure follows from the table (35.24 − 32.46 = 2.78 s). I found no case where the proposal is wrong. The fixer's added sentence that warm runs used a cache already holding both variants rests on the earlier summary's note about production builds. I couldn't check that claim.
- **F2:** The replacement sentence is correct. The static link carries its own C library, so the farm machine's one plays no part. The fixer split it over two lines to pass the comment-length lint. That keeps the meaning and breaks nothing.

Calls made:
1. `grep -n "Channel\|ldflags" tools/deploy/main.go`: to check the dev stamp and ldflags assembly. The context showed `buildCommand` but not `run()`.

I created no throwaway repositories.
