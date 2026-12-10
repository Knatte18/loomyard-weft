```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the fix set for agreement with its sibling code, docs and cross-references (fix-code-consistency).

Unchecked sets: none. I reran the searches for F2, F5, F6, F9 and F10.

**MEDIUM: `_lym/landing/summary.md:16` and `:19` contradict the new bullet at `:52`.**
- F2's twin in the change description was left as it was.
- Line 16 still lists `filter.<x>.clean|smudge|process|required` as overridden keys.
- Line 19 still says the neutral value is "an empty filter with `required=false`".
- The F2 fix removed `required` from `neutralFilterValues`, and the new bullet at line 52 says "A repository filter's `required` is not overridden".

**LOW: the `confinedArgs` doc at `internal/gitexec/confine.go:81` keeps the overclaim F6 removed elsewhere.**
- It still says "They override each program-running key the repository's own config sets."
- F6 reworded that claim in doc.go, PATTERN, the README and the study to what the code overrides. This twin was missed.

**LOW: the file header at `internal/gitexec/confine.go:2` overclaims too.**
- It still says "so that no hook and no program the repository's own config or attributes name runs under lym's git."
- The package doc's Bound says some program-running keys are not overridden, such as upload-pack and the `ext::` rewrite.
- So the header claims more than the code does, which is F6's premise.

**Not findings:**
- `docs/research/llm-code-run-unconfined.md:218` still says `post-checkout.user`, but it is the study body, a dated report the review rejected.
- `writeFileAtomically` callers are all updated (`gitexclude.go:66`, `hook.go:43`).
- `cmd/lym/destructiveguard_test.go:89` keeps its gitexclude.go entry, and hook.go has no `os.Remove` of its own, so no new entry is needed.

Tool calls:
1. Grep across .md and .go for the review's stale phrases (F2, F5, F6, F10 sets), which my context only showed at the review's named sites.
2. Read the header of confine.go and listed the docs naming the hooks directory and the `writeFileAtomically` / `InstallPostCheckoutHook` callers, which my context lacked repository-wide.
3. Grep of `_lym/landing/summary.md` for required/neutral-filter wording, since my context showed only its Design decisions section.

I created no throwaway repositories.
