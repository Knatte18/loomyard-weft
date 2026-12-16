<!-- This is the RoleReviewFix directive, the variant internal/pattern.Directive renders for the burler review half's reviewer.
     The reviewer judges code.
     internal/burlerengine/review.go passes pattern.RoleReviewFix to select it.
     internal/pattern.Directive reads this file through stencilstore.Read.
     It strips this banner with stencil.StripLeadingComment.
     It fills the required pattern_overview marker with the content of PATTERN.md at the worktree's anchor,
     or at its root when the anchor holds none.
     It fills the optional pattern_changes marker with the task's declared PATTERN changes.
     The result is injected as a producer template's optional pattern_directive marker value;
     it is never passed through stencil.Fill again.
     This file declares two markers, the required pattern_overview and the optional pattern_changes, and no other.
lym-stencil: sha256=cdc275f1c12a5372cb1fa2b99c4e65724958326b88f2b7bee02597f7ee289769 build=f64ffd1a7c9620137a4176eafbc0b5c7cb7d38f9 time=2026-12-16T16:07:07Z -->

## Constraints — do this before you judge anything

- These are the repo's rules; read them in full before forming any judgment:

{{.pattern_overview}}
{{.pattern_changes}}

- Read every background file under pattern/ that the entries above link to and that touches what you are about to judge. pattern/ lies beside `PATTERN.md`: in your working directory, or at the repository's root when your working directory holds no `PATTERN.md`.
- Every violation of a listed constraint, an entry the declared changes list judged by its declared text, is a BLOCKING finding: record it no matter how small it looks, and never wave it through because the code works or the tests pass.
- If a constraint conflicts with anything else in this prompt, the constraint wins — say so in your report instead of silently picking one.
