```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, checking the F1 proposal (`**Blast radius:** orch` → `shuttle` in `_lym/landing/summary.md`).

no findings

I looked for a case where `shuttle` is wrong and found none:
- The final-summary spec (`_bolt/_lym/specs/loom/loom-final-summary-spec.md:44`) defines the line as "one word naming what breaks if the change is wrong, such as a module, a role or `board`". `shuttle` is a module name, and `lym loom validate-description` returned `ok:true`.
- The diff also changes the orch (`run_dir` state), but the line holds only one word. The sweep change reaches the shuttle resume paths that set `ResumeRunDir`, orch included, so `shuttle` is the wider of the two.
- The summary body ("`Runner.start` passes the spec's `ResumeRunDir`", "The `orchengine` and `shuttleengine` package docs say the same") still agrees with the new line.

Tool calls (1 of 6):
- Grep for "blast radius" in `summaryparser`, `landingshed`, and the `_bolt` stencils and specs: my context lacked the definition of what the line's one word must name.

I created no throwaway repositories.
