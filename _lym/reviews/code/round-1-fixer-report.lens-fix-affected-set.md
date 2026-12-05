```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: check that the F1 fix covers every site with the same no-runner / rule-conflict wording.

F1's premise is a single passage, so I ran one search for the wording across `contracts` and `internal`. It found no second copy of the merged rule-conflict and no-runner text. The only other hit is `internal/heddleengine/board-policy.md:78`, which says the entry body states who runs each trial program and from which directory. That is the policy side and agrees with the fragment, so nothing was left unchanged there.

Unchecked: none.

Calls:
1. `grep -rnE` over `contracts` and `internal` for the passage's key phrases, to list any twin of the changed text; my context held only the one file.

No throwaway repositories created.
