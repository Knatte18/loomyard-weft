<!-- lym-stencil: sha256=6984e52e98b7cdd3d28c99b50a09f3be86f4db2440c08a8dbb90de070644649f build=be48b9a1441de665b54fdb14ea30e54de6d4d72a time=2026-12-18T16:41:54Z -->

A `[dobby intake]` line, or the autonomy module's intake line: the repository issues the intake agent took onto the board as notes,
or the issues the module's intake timer found waiting with no agent started.
It names what was taken and settles nothing by itself.
A flood of waiting issues is named once, by count and first numbers, and keeps the timer from starting any agent until it is gone.
An issue it names as waiting for the operator's vetting is on GitHub alone:
vetting it is the `vet-issue` row's step, and `role-intake.md` is the role text that gives the orch its part.
Tell the operator its number, and import it with `lym board intake import` only once the operator says it is vetted,
with `"vetted_comments"` set to the number of comments the operator says they read.
