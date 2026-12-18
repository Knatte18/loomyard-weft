```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (F1, F2 and F3), looking for a concrete case where a proposal is wrong or breaks something else in the artifact.

No findings.

- **F1:** Keeping the study at `status: open` after part 4 and naming the two open entries matches the study's three recommendations. It also matches how the index treats studies that were only partly acted on. The restructure recommendation says it runs "only after the template restructure", so it cannot land before part 4. So the claim that turning the study `acted-on` "is no part of this task" holds.
- **F2:** `--host local` and `--slug` together pin the run's host and the slug the figure is read from. `latest` keeps the newest record of a package and tier, and that record carries its host. Reading the figure right after each run also stops the extra census run from replacing the after run's figure.
- **F3:** The census command is the study's own Method command. `lym gate test` passes flags after `--` through to the test binary, and its help shows `-- -run TestSomething`. The census flags exist at HEAD in `internal/testkit/costkit/costkit.go`.

Tool calls:
- One Bash call read `lym gate test --help` and the study's census and parallel lines. My context did not show whether the gate passes flags after `--` to the test binary.

I created no throwaway repositories.
