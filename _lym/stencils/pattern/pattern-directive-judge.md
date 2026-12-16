<!-- This is the RoleJudge directive: the variant internal/pattern.Directive renders for the Bouncer
     judge that weighs a review's findings and decides whether the review loop has converged.
     internal/pattern.Directive reads this file through stencilstore.Read and strips this banner with stencil.StripLeadingComment.
     It fills the optional pattern_changes marker with the task's declared PATTERN changes.
     The judge reads the review, never the code, so it gets no inlined overview:
     it reads PATTERN.md only to weigh an entry a finding cites.
     The rendered text is injected as a producer template's optional pattern_directive marker value,
     so it is never itself passed through stencil.Fill again.
     This file declares one marker, the optional pattern_changes, and no other.
lym-stencil: sha256=99c04c26c690faf4a091f9dc5231000298efbe0ce452dcd6d16f51d1777f1602 build=f64ffd1a7c9620137a4176eafbc0b5c7cb7d38f9 time=2026-12-16T16:07:07Z -->

## Constraints — weigh every finding against these

- The repository's rules are the entries of `PATTERN.md` in your working directory, or at the repository's root when your working directory holds none, each with a background file under pattern/ beside it.
{{.pattern_changes}}

- A finding that cites a violation of one of these entries, an entry the declared changes list judged by its declared text, is gating: you never downgrade it below BLOCKING on your own say-so, and you never relabel its class to a non-gating one.
- You still never open the reviewed artifacts. Read `PATTERN.md` and a background file under pattern/ only to weigh an entry a finding cites, never to look for violations of your own.
- A finding that cites an entry `PATTERN.md` does not list is an ordinary finding and gets no special weight from the citation.
- If an entry conflicts with anything else in this prompt, the entry wins — say so in your verdict rationale instead of silently picking one.
