```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes cover every member of the sets under F1 to F4.

No findings.

- F1: the stencil's other "leaves open" sites are unaffected.
  - `loom-fragment-arbiter-fix.md:20` is the fix-fragment's rule for a fixer, not the tackler hand-back path, so the exception does not belong there.
  - `loom-template-arbiter.md:206` rules open questions at an escalation and does not touch the hand-back.
  - Line 182 is the only general rule that contradicted line 158, and it now carries the exception.
- F2, F3 and F4 premises are not sets. The one new `TestGoDriver_Settle` row covers the one guard the review named.

Tool calls:
1. `grep -rn "leaves open|leave open|left open"` over `contracts/stencils` and `docs/overview.md`: the other sites that restate the hand-on rule, which my context lacked.
