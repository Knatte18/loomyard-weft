no findings

Only F1 was checked; F2 to F4 are `decision`-class findings the fixer does not own, so they are left unchecked.
A search for `no hub layer`, `hub layer holds` and `area setting` over `.md`, `.go` and `.yaml` files, excluding `_lym`, `.lym` and `.scratch`, hits only the rewritten text in `pattern/PATTERN-config-layers.md`.

Tool calls (1 of 6):
1. grep -rniE over the repository for the three phrases; the context held only the pattern file.
