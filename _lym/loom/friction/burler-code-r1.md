# Fixing code review round 1: the farm ran short of space during gate runs

Two `lym gate test --guards` calls got `the farm ran short of free space during the run` for tier0 on septim and reran it on the hub, which added minutes of slot waits.
One of them also failed guard tier1 with a vet error in a truncated cgo file of a third-party tree-sitter binding; the same command passed on the next call with no change.
