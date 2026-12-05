# A tackler hand-back goes to the arbiter before the orch, with a recommended option first

`full-tackler-arbiter` · Task · feature, arbiter, shed, loom, stencil · starting · Worktree-Create

Decision record: [Sketch](decision-full-tackler-arbiter.md)

Depends on: [`full-arbiter-rulings`](design-full-arbiter-rulings.md)

Filed from the Sketch `full-autonomy-real-rules`.

Takes: D6 with the operator's added entry of 2026-12-05: at full a writer row blocked with class unnamed goes to the tackler as today; a tackler hand-back goes to the arbiter before the orch; the arbiter takes the tackler's recommended option or its own when the call stays within the entry's goal and record, records it with lym loom decision add --by arbiter and resumes the run, and hands on to the orch for D3's hand-on cases or a call needing the view across runs; the tackler's hand-back names one recommended option first; each call records a hub event with its actor and class lym-settle. No fresh writer retry is added.
Delivers: A tackler hand-back within the entry's scope settles without waking the orch.
Exports: the arbiter case for a tackler hand-back in shedarbiter and arbiterstop's eligibility for it

The part changes these packages:

- internal/sheddriver (about 300 changed lines)
- internal/shedarbiter (about 200 changed lines)
- internal/arbiterstop (about 60 changed lines)
- internal/loomcli (about 80 changed lines)
- contracts/stencils/shed (about 30 changed lines)
- contracts/stencils/loom (about 40 changed lines)
