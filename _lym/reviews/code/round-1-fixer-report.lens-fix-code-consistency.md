```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fixer's change set agrees with its surroundings and covers each finding's whole set.

**Sets left unchecked:** F8 (other docs with per-verb prose). F5 has no set.

**Findings**

1. **MEDIUM**: `contracts/stencils/stencils.go:283` and `:289`, the F7 rewording. The new comments state includes that the code does not have.
   - `LoomFragmentCardClaims` now says "Each text that writes or reviews plan cards includes it by name", and `LoomFragmentRenameMechanic` says "Each plan-writing prompt includes it by name".
   - Only `loom-block-plan-cards.md:77` and `:79` include them by name, plus `loom-rubric-plan-review.md:153` for card claims.
   - `loom-template-plan.md:89`, `loom-template-parts-chair.md:73` and `loom-template-part-writer.md:59` include the block, not the fragments.
   - `webster-template-plan-fix.md` writes plan cards and includes neither the fragments nor the block.
   - A form that names the group and stays true: "The plan-cards block includes it by name, and so does each rubric that reviews cards". For the mechanic: "The block that states the card format includes it by name."

2. **LOW**: `contracts/specs/loom-final-summary-spec.md:25-26`, the F3 sentence. It states the title cap twice: "refuse a title of more than 72 characters (a title is at most 72 characters)". The parenthetical adds nothing and seems to be there only to keep the phrase `jobPhraseRows` matches. One wording can carry both: "also require a title of at most 72 characters and a non-empty body, and refuse a `Co-Authored-By` line".

3. **LOW**: `contracts/stencils/stencils.go:276`, a twin F7 left as it was. The `LoomFragmentRunLimits` comment is also new in this change and still lists its includers ("the review-file format and the arbiter"). That is the same perishable list F7 fixed in the three comments beside it.

The other searches found nothing stale:
- **F1:** `loom-template-plan.md:54` and `darn-template-write.md:103` keep their own timing lines.
- **F2:** no "canonical section" pointer remains.
- **F4:** I found no doc claiming the verb is on the read-only allowlist.
- **F6:** `specverb.HubOfCwd` is the only copy of the cwd-to-hub body left.

**Tool calls**
1. Grep of `stencils.go` for includer lines: my context showed only the F7 span.
2. Grep for copies of the hub resolver (F6): my context did not show other packages.
3. Grep for drop-timing wording (F1): my context did not show every reader.
4. Grep for rename-mechanic pointers and read-only mentions (F2, F4): not in context.
5. Grep for `specverb` docs and title-cap claims (F3, F6): not in context.
6. Grep for the fragments' include sites and the plan fixer (F7): not in context.

I created no throwaway repositories.
