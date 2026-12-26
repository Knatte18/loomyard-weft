```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposed wording for F1, which the fixer applied as written.

- **LOW**
  - **Changed text:** the last line of `contracts/stencils/landing/landing-fragment-earlier-facts.md`, "Apart from such a count of how often something occurred, every figure, a size or a test result included, comes from the current tree and the run records."
  - **Summary:** the proposal put the new sentence on one line of about 150 characters, past the 120-character limit.
  - **Evidence:** the `scribe:prose` rule says "Keep each line under 120 characters of text", and the line has no URL or code span that would exempt it. Breaking it after "occurred," keeps the wording and the two-space indent.

I found no case where the wording itself is wrong. The count exception matches "how often it occurred" in the same item. It also agrees with check 2 and the added source line in `landing-template-describe-review.md`.

Tool calls: none. I created no throwaway repository.
