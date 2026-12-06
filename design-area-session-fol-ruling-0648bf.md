# Decision for area-session-folders: Keep the whole-Bolt-checkout grant with write. State in SessionPlaces.Bolt's doc comment and in docs/overview.md that a narrowed session can still rewrite the config, stencils, specs and board that hub-wide sessions read from the Bolt checkout.

`area-session-fol-ruling-0648bf` · Note · enhancement

The arbiter of run area-session-folders ruled finding F7 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Keep the whole-Bolt-checkout grant with write. State in SessionPlaces.Bolt's doc comment and in docs/overview.md that a narrowed session can still rewrite the config, stencils, specs and board that hub-wide sessions read from the Bolt checkout.

Follow-up, which the run does not wait on: A later task may grant the Bolt checkout read and execute only, with write on just the subpaths task sessions write, each found through fabriclayout and lymdirs.
