<!-- lym-stencil: sha256=ee6734a66b7fe55dcda51b3fe6038267660508a724574029a6877a7769782725 build=16a933a1f8639b12b7b1bce21ed9718ad9e6abff time=2026-12-15T17:44:47Z -->

A `[dobby intake]` line: the dobby reports the repository issues it took onto the board as notes.
It names what was taken and settles nothing by itself.
An issue it names as waiting for the operator's vetting is on GitHub alone:
vetting it is the `vet-issue` row's step, and `role-intake.md` is the role text that gives the orch its part.
Tell the operator its number, and import it with `lym board intake import` only once the operator says it is vetted,
with `"vetted_comments"` set to the number of comments the operator says they read.
