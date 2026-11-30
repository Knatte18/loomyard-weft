```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning each finding's search to check the fix covers every member.

Findings left unchecked: none.

no findings

- F1 ("shortest prefix" claim): the change description no longer carries it. The only other copy of the claim outside the review records is `_lym/discussion/decision-record.md:32`, which the review already names and sets aside.
- F2 (claim that `41c7557e0` deleted the constants): `summary.md:6-8` was the change description's only site asserting that the commit deleted them. Line 24's "deleted assertions" still agrees with the new text, and neither constant name turned up under `internal/` or `contracts/stencils/darn`.

Tool calls:
- grep for "shortest|shorter match" across `_lym`: my context lacked a search for other copies of F1's claim.
- grep for the constant names and "deleted" across landing, discussion, `internal` and the darn stencils: my context lacked a search of these sites after the edit.
