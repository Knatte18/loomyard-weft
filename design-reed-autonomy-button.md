# Reed status line button that sets the autonomy level

`reed-autonomy-button` · Task · enhancement, reed, config · draft

## Idea (operator, 2026-12-03)

Reed's status line gets an autonomy button beside its `slack` and `away` buttons.
It shows the hub's `beam.autonomy` level and steps it on click, off, on and full,
so the operator can turn on full autonomy in the evening with one click and walk away.
A click writes the setting through `lym config beam`, as a hand edit would, so the change is committed and the orch sees it.
