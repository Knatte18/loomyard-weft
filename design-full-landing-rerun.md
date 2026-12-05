# At full lym re-runs once a landing halted on a transient kind

`full-landing-rerun` · Task · feature, landing, shed · draft

Decision record: [Sketch](decision-full-landing-rerun.md)

Depends on: [`full-tackler-arbiter`](design-full-tackler-arbiter.md)

Filed from the Sketch `full-autonomy-real-rules`.

Takes: D5 whole: a typed landing-halt kind set at every halt landingshed.HandsBack admits, persisted beside the run's status; the two transient kinds; the driver's landing hand-back rule asking the landing-rerun row and re-running once per Finalize visit, kept across a driver restart; the re-run as a lym-settle event with actor lym. The D4 and D5 criterion stands as the later entries amend it: the grant follows the arbiter's yes (added entry on the arbiter's extra-round judgement), and the raised cap's stop is the orch's knock-off, written as the code's current severe halt until full-knock-off renames it.
Delivers: A landing halted only by test packages over budget under load, or by memory pressure, lands on its one re-run without waking the orch.
Exports: the landing-halt kind type in landingshed and its field on shedengine.Status

The part changes these packages:

- internal/landingshed (about 450 changed lines)
- internal/shedengine (about 50 changed lines)
- internal/shedrun (about 60 changed lines)
- internal/sheddriver (about 300 changed lines)
