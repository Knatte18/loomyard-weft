---
round: 1
ledger:
  - key: green-rule-names-no-call-outside-changed-go-packages
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: fixscope-test-asserts-static-prompt-prose
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings.

The gating one says the new definition of green, a guard-test gate call over "the packages the fix changed", names no targets for a fix that changed no Go package, or for a hub whose scoper is python, dotnet or typescript.
Its fix changes the rule the fixer is held to, so the new wording needs a fresh review.
The review marks as unverified how non-go scopers take explicit targets.

The other says two substring assertions added to `TestComposePrompt_FixScope`, and the doc-comment line about them, check static prose and would pass with either rule inverted.
Its fix is the deletion of those three lines.

The review reports that the commit rule (pathspec commits naming their own paths) held in a throwaway repository for the shapes it tried.
