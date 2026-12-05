```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F2, F3).

The merge-tree is clean, and fslink and lymcwd now match main exactly. The F2 proposal holds.

**MEDIUM: F1/F3 leave an implementer with no move when a `Uses:` span turns out to be needed mid-edit.**
- Changed text: `weaver-template-batch.md` step 2 and `webster-body-implementer.md` step 2, "decide which before the card's first edit". Webster adds "Never read one file in slices over several turns" at line 64.
- Case: a card edits a member that calls a `Uses:` member. The edit only shows it needs that member's signature after the first edit is under way.
- The new text bounds every `Uses:` read to the up-front message and says nothing about this case. An implementer either guesses or reads between edits, which is the contradiction F1 was meant to remove.
- The reviewer's proposal is the cause, so the fix carried it out faithfully. Nothing in the text says what to do when the up-front choice was wrong.
- A one-clause fallback fixes it: a span missed up front is read in one further message, never a whole file.

**LOW: F3's "listing the package's directory" adds a step that the "one message" wording hides.**
- Changed text: "found by listing the package's directory before that read when the card names none", in both stencils.
- The listing is a call of its own, before the read message, so "read in one message" no longer holds literally for a package target.
- The sentence does say "before that read", so it is not wrong. It leaves open whether the listing may come in the same message as the other targets' reads, which it can, since the other targets' paths are known.
- Likewise, a `Uses:` package entry, which the new sentence allows, has no way to be narrowed to spans before it is listed.

**LOW: the F1 wording in the Webster header is ungrammatical.**
- Changed text: `webster-body-implementer.md:8`, "what the card changes up front, of what it only uses, the spans its edits need".
- The clause has no verb for "the spans its edits need", so it reads as a fragment. This is the reviewer's proposed wording, carried over verbatim.
- A reader can still parse it, so it is only a wording defect.

**No finding on the F2 change.** The only claim I could not check is the summary line's "the same entries the parent branch carries". The review shows main carries both entries, but I did not establish that "the parent branch" is main.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `git diff main HEAD --stat` over fslink and lymcwd, `git merge-tree --write-tree main HEAD`, and a grep of the plan spec for `Uses`. My context did not show whether the F2 conflict was gone, and I wanted the `Uses:` grammar lines.
