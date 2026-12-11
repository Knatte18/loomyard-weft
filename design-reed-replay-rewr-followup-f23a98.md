# Close the reed launch-script window tented sessions can rewrite

`reed-replay-rewr-followup-f23a98` · Task · enhancement, reed, shuttle

Depends on: [`reed-replay-rewrap`](design-reed-replay-rewrap.md)

reedengine's stageLaunchScript writes each launched or revived strand's composed line, tenter wrap included, to <anchor>/.lym/reed/launch/<guid>.sh. The pane's shell runs outside every tent and sources that file only after its login shell boots. A tented process of the worktree that can write the anchor's .lym can replace the script in that window and run code outside tenter. Run reed-replay-rewrap accepted this gap because it predates that change and its goal named reed.json alone. To close it, write launch scripts under a directory that tenter's policy does not grant to sessions (named through internal/lymdirs), or type the whole wrapped line instead of a source statement. Either fix first needs a check of which directories the hub's _tenter policy grants.

The arbiter of run reed-replay-rewrap left this work outside the run when it ruled finding F9 of round 2 at Code-Bouncer: Accept the gap for this task and change no code. The fixer adds a statement to _lym/landing/summary.md under ## Design decisions: a revived or launched line runs from a launch script at <anchor>/.lym/reed/launch/<guid>.sh, and a tented process of the worktree may still rewrite it between reed writing it and the pane's shell sourcing it. The statement adds that closing this is left to a later change.
