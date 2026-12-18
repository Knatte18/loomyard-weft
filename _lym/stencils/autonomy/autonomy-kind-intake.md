<!-- lym-stencil: sha256=61375bbd60e2e1613456da591141cde21b22db6bacb5dc9566cdab254326ad7e build=e9d3b762221bcd6ab8623289ed9d22ba14888550 time=2026-12-18T14:40:19Z -->

A `[dobby intake]` line, or the autonomy module's intake line: the repository issues the intake agent took onto the board as notes,
or the issues the module's intake timer found waiting with no agent started.
It names what was taken and settles nothing by itself.
An issue it names as waiting for the operator's vetting is on GitHub alone:
vetting it is the `vet-issue` row's step, and `role-intake.md` is the role text that gives the orch its part.
Tell the operator its number, and import it with `lym board intake import` only once the operator says it is vetted,
with `"vetted_comments"` set to the number of comments the operator says they read.
