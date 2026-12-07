```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F7 change set.

1. **MEDIUM**: `docs/overview.md:2345-2346`, the twin of the new hand-on bullet in `autonomy-answerer.md` (F1), was left as it was.
   It lists when the answerer hands a question on: "a design choice the record leaves open, widens scope, needs a view across runs, leaves the answerer in doubt, or outlasts the deadline".
   The stencil now also hands on every request to approve a raddle proposal or to name what to change in one, and the list omits that case.

2. **MEDIUM**: the new sentence in `contracts/orchrole/orch-role.md`, `## A raddle split's approval` ("handle it by this section, never by the forward's narrower-reading rule"), contradicts a sibling in the same file.
   `## The autonomy module's mail` says "Read that file and do what its instruction says: the operator's one rule for such mail is that you do", and "Act on the instruction alone".
   That section names no exception, so at `full` an orch holds two opposite directions for a forwarded raddle ask.
   The forward's instruction ends with `autonomy-question-narrow.md`, "Answer a design question with the narrower reading."
   Naming the exception in the autonomy-mail section, or wording the new sentence as how to carry out the forward's "Answer it yourself", would remove the clash.

3. **LOW**: `_lym/landing/summary.md`, `## What changes`, no longer covers the whole change.
   "The orch's role" says nothing about a forwarded `[autonomy] question` ask.
   No bullet says the answerer must now hand a raddle approval on, which changes `autonomy-answerer.md`.

I found nothing stale for F3–F7. `ProposalChanged` (`internal/reportengine/raddle.go:33`) compares hashes and names no approver, so the F7 wording agrees with it. The test case name `AProposalTheOperatorChangedIsFlagged…` is outside the change set's reach in any way a reader of the docs would see.

No throwaway repositories created.

Tool calls:
- grep over `docs/overview.md`, `autonomyengine/doc.go`, `stopclass` and the operator-changed wording: my context did not show the twins of the answerer's hand-on list.
- `sed` of `docs/overview.md:2340-2350` plus a grep of the report code: my context did not show that paragraph or how "changed" is computed.
