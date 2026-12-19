# Running the card gate for 14-batten-tier0-rig-wiring

The first full gate call ended in exit 1 after two long slot waits, although tier0 and tier1 had passed:
the farm peer septim ran another lym build than the hub (d99d7cde19f6 against 14df23bf77a0), and the refusal asked for steps only the operator can take.
The same command passed on the next call with no change to the machine.

The "Move" of `intentionallyNil` had to be retyped whole (about 230 lines), then quoted whole again to delete it,
since shell edits are refused and no move verb was offered.
