```yaml
lens: fix-consistency
outcome: reported
```

No findings.

I checked three twins of the changed text, and none was left stale:
- **Stencils:** the "never a path under `_lym`" sentence appears only in `gatefix-body-darn.md:20` and `gatefix-body-card.md:30`, and both now carry the reply-file exemption. The darn body's "Never commit a path under `_lym`" line (line 24) is correctly left as it was, and the plan and discussion bodies hold no such ban.
- **Tally columns:** `FixerTally` is rendered only in `fixersmarkdown.go`, where the header and columns both gained `Pending` and `Terminal`. The JSON output comes straight from the struct tags, so it needs no separate edit.
- **Old scratch path:** the only remaining `scratch`/`gatefix` reference in the repo is the legacy-dir seed in the test inputs, which is intended.

Calls made (one):
1. `grep` over `contracts/stencils/gatefix/`, `.go` and `.md` files, for the `_lym` ban twin, the tally-column twins and stale scratch `gatefix` path mentions. My context lacked the plan and discussion bodies and the other renderers of the tally.

No throwaway repository created.
