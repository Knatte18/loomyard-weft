```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F12 fix covers every member of its set, meaning the cases that depend on state from the removed cases and the cover claims that rest on the kept case.

Unchecked findings: none. F12 is the only finding.

no findings

- **State the removed cases leave behind:** they write only `calc/calc_test.go`, through `writeTest`, whose only callers are the two removed cases. The three later cases are the only ones that run after that write, and the added Intent text names all three.
- **Cover claims on the kept case:** `_lym/plan/11-gatecli-deletions.md:44` is the only one in the plan. With the added call, the kept case has changed tests in both `calc` and `other`. By my reading of `judgeRedFirst`, merging the two into one group would then give an unjudged exit rather than green. I did not run this.

Tool calls (1 of 6):
- One grep for `writeTest`, `calc_test.go`, the kept case and `testsByPackage` across the plan and `internal/gatecli`, because my context did not show every reference to them.
