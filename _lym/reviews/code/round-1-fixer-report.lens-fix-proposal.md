```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out.

**1. LOW: the F7 outcome text, in `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` and `docs/research/README.md`.**
- The problem comes from the proposal itself: restoring the earlier clauses and then appending this change's outcome.
- The new sentence says 15,788 git processes were measured "before the hub templates were shared, the landing flows cut and the rules moved".
- The restored clauses just before it already say the tests "became one broad test per family and hub shape over registered templates" (`ts-loomcli-families`), with hubs shared earlier still (`ts-loomcli-pusher`).
- So a reader takes templates to have been shared before this change, and the baseline reads as predating that earlier work.
- What this change did was reduce the templates to one per hub shape. Wording such as "before the templates were cut to one per hub shape" would say that.

I found no concrete breakage in the F2, F3, F4, F5, F6 or F8 proposals as carried out. I also found none in the F1 entry points (`c.wire`, `ownerOf`, the `circling continue` verb).

Outside my lens and unchanged by this round: `wiringfamily_treescope_test.go` passes `darnVerifySource(...)`, a helper below `verifySource`, into `landingDeps`. The summary now says every step enters through a constructor, wiring member or verb, which holds only if such arguments don't count as entry.

I created no throwaway repositories.

Tool calls:
- Grep for production functions called by the `readsfamily_*` and `wiringfamily_*` tests: my context did not show all of those files, which I needed to test the summary's "each step enters through" sentence.
- Grep for the call sites and definitions of five of those functions: their use was not in context.
- `sed` of `wiringfamily_treescope_test.go` lines 35-85: the file was not in context.
