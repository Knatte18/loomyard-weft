```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (fix-proposal lens).

no findings

I tried these cases and none broke anything:
- **F2:** one judge across `liveHubGeometries` caches either its reading or its scan error, and the loop already returns on the first error. Inside the hub's own area, `areaStanding` returns before it consults the judge, and every other caller makes a fresh judge, so their answers are unchanged.
- **F3:** the new row failed on all three passes with the code broken. It counts calls to `AreaOff`, not `/proc` scans, which is what the proposal asked for.
- **F4, F6, F7 and F1's description rewrite:** I found no contradiction with the code in my context.

I made no further tool calls and created no throwaway repositories.
