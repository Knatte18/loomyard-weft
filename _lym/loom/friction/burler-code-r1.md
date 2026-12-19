# Fixing code review round 1: the gate refused the farm

`lym gate test` waited for a farm slot, then refused the call because the farm on septim runs a different `lym` build than this hub.
The refusal says the hub's gate runs stay on this machine, yet the same call kept refusing until `--host local` was added.
Its way forward names peer steps and not that flag.
