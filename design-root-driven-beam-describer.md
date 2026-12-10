# Rewrite a root-driven beam's description and word its Beam-Await notices for the dobby that drives it

`root-driven-beam-describer` · Note · enhancement, dobby

A root-driven beam runs no dobby of its own, so no describer agent rewrites its change description after a member lands: only a self-driven beam's dobby wires the describer.
The dobby that drives a root-driven beam already asks its landing; it could run the describer for it the same way.

Beam-Await's dobby-down notice for a root-driven beam reads the driving dobby's liveness but still names `lym beam start <beam>`, which refuses a root-driven beam; it should name the start of the worktree that drives it.