verdict: escalate

## Parent changes

## Fixes

## Conflict

No test failed and nothing compiled wrong, so there is nothing to fix on the task branch; I made no commit.
The landing gate never ran: its log ends with the call's host as farm and no listed peer able to take tier2.
The farm on septim runs lym build 640e73fa36fb, this hub runs build f0f8dc96c44b, and this machine holds no verified release.
`lym gate status` still reports the same, with the farm `up: false`.
The way forward is the operator's: install the hub's `lym` on septim through the peer setup script from a shell outside any lym session,
or let the gate run on this machine.
The decision record pins the farm host only for the tier2 after-figures run, not for the landing gate,
so whether Finalize may run its gate on this machine instead is a decision the record does not make.
Once the farm takes runs again, or the gate runs locally, Finalize can re-run its gate on head 1b4b2170a unchanged.
