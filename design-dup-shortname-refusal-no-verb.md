# A shortname clash refuses hub-wide writes and names no verb to clear it

`dup-shortname-refusal-no-verb` · Task · enhancement, creel, fabric · running · Code-Burler-Review

## Seen

Found in the third tenter trial (`docs/research/area-trial-sandboxes-round-3.md`).
Two hubs on the machine read the shortname `sbone`: the hub and a leftover clone.
A sandbox writer could not write the hub config until the operator deleted the leftover clone.
The refusal names no verb or step that clears the clash.

## What to build

Every refusal of a shortname that two hubs read (`internal/hubregistry`, `internal/sandboxhub`)
states the way forward in full: which paths clash, what removes the extra one, and that the operator takes that step.
When an existing `lym` verb clears the clash, the refusal names it.

No new verb, and no agent gains a way to delete a hub.
