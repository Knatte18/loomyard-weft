```yaml
lens: fix-code-consistency
outcome: reported
```

I checked F1 and F2 for consistency, meaning sibling sites the fixes should also have changed.

Lens list (findings whose set I left unchecked): none.

no findings

- F1: one grep of all markdown outside `_lym`, `.lym` and `.scratch` found the study's fixed slugs listed in two places only: the preamble `outcome` (`docs/research/bug-hunt-sessions.md:11`) and the index `Outcome:` line (`docs/research/README.md:65`). Both now add `orch-usage-limit-lost-on-save`, and the two lines match word for word.
- F2: the same grep found the old wording ("cursor included", "nothing of this tick") nowhere else under `internal/`. No sibling comment is left stale.

Tool calls:
- One grep of `.md` files for the study's slugs and of `internal/` for the old comment wording. My context had neither the full list of sites naming the study's fixed slugs nor whether the old phrase appeared anywhere else.

I created no throwaway repositories.
