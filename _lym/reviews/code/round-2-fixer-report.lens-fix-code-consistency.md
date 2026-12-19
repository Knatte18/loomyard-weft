```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F5 doc fix (the added sentence in `pattern/PATTERN-test-speed.md`).

Sets left unchecked: none. F5 concerns one sentence in one named section.

No findings. The added sentence agrees with:
- the cost baseline section of the same file ("drops the package's baselines and keeps them open for the change's task, whose landing sets them again");
- the `RaiseBaselines` comments in `internal/gateslot`;
- the raise help in `internal/gatecli/baselineraise.go`.

The stencils and advice strings that name the raise verb say nothing about cost baselines, so none contradicts it, and the ruling asks for the sentence only in the test count section.

Tool calls (1 of 6): one grep for texts that describe the raise verb, because my context did not show which other files name it. I created no throwaway repositories.
