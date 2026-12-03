# A later launch in a run waits for account room

`launch-waits-account-room` · Note · feature, claude, shuttle

Depends on: [`account-pick-admission`](design-account-pick-admission.md)

## Seen (2026-12-03)

`account-pick-admission`'s board body carried an operator decision (2026-12-02):
a later launch in a run that no account admits is not started, but waits for account room, shown in the overview.
The run's decision record did not carry it (D9 and D10's Bound say the opposite), and the change does not build it:
only dobby's run start is held, and a later fresh auto launch inside a run goes ahead on the order's fallback account.

## Idea

Hold a fresh auto launch inside a run while no account admits it, as dobby holds a run start,
and show that wait in the account overview beside dobby's "waits on account room".
