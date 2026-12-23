```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 to F5 change set agrees with its surroundings and covers the sets it had to cover.

Sets left unchecked: none. F4's new wording says "any role" and names no roles, so there was no role list to cover.

no findings

Tool calls:
- grep for retired-skill wording in `contracts`, `docs`, `internal`, `cmd` and `tools`: my context only showed a narrower "comment skill" search. It showed no stale twin of the F3 or F5 changes.
- grep for test-economy and critical-case users: needed to find the siblings of the F2 sentence. The output was too large to read, so I ran the narrower search below.
- grep for "costly", "broke before" and "critical" wording: needed to check F2's twins. The rubric's "broke before or guards something critical" at `contracts/stencils/loom/loom-rubric-code-review.md:175` and the fragment's other lines still agree with it.
