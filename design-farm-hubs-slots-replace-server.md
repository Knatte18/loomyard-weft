# Two hubs paired with one farm under different gate.farm.slots replace each other's server

`farm-hubs-slots-replace-server` · Note · bug, farm, gate

## Seen (budget-finding-farm-draining, Code-Review round 2, seen but not raised)

Two hubs paired with one farm machine under different `gate.farm.slots` values replace each other's farm server on each explicit `lym gate farm start` or `pair`.

## Idea

Keep one server per farm machine whose slot count does not flip between hubs, such as the machine layer's value or the larger one, and say in `pair` output which value holds.