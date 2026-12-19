# Card 8 — docs-and-study

**Edit:**
- `docs/tenter-network.md`
- `docs/research/tent-grants-by-tool-query.md`
- `docs/research/README.md`

**After:**
- `2-agent-cache-policy`
- `4-tent-settings`
- `5-resolved-path`
- `6-npmrc-probe`
- `7-codex-agent-cache-root`

**Intent:**
Close the study and state the budget path (D9, D12).

- `docs/tenter-network.md`'s "What the block bounds" list gains a bullet.
  It says a download a budget refuses shows as tenter's budget event, which the prime's dobby sends to the orch.
  It says the operator raises the budget in the hub's `_tenter/` copy from a host shell and approves it again on each machine.
  It says no language has a trusted route for a credentialed feed, so a hub whose restore needs one keeps `shuttle.tenting` off.
- The same list's bullet on the proxy events of 2026-12-18 and 2026-12-19 measured a start under the `session_bytes` budget of 16384, which that bullet keeps as its record.
  It gains a sentence: the shipped policy now sets `session_bytes` to 1048576, tenter v0.16.0's figure, which leaves room for the 16 parallel NuGet tunnels it measured.
  Its last sentence, that a restore needing a download is expected to fail under such a budget, is scoped to the old budget of 16384.
- `docs/research/tent-grants-by-tool-query.md`'s preamble sets `status: acted-on`.
  Its `outcome` opens with `acted-on;` and names this change.
  The change bumps lym to tenter v0.16.0 and takes its lym-agent fixture whole, `session_bytes` 1048576 included: the per-hub `${agent_cache}`, the tent blocks of the language rows, the toolchain exec grants and the resolved `PATH`.
  It also names the npmrc probe, the `/etc` `except` list, the removed git config grants, `required: true` and the private places' sizes.
- `docs/research/README.md`'s index entry of that study gets the same `Outcome:` line, opening with `acted-on`, so `cmd/lym/researchpreamble_test.go` holds the two equal in status.

**ImpactSummary:** Three docs change, and the network document's budget figure follows the shipped policy; `TestResearchPreamble_ListedReportsOpenWithThePreamble` reads the study's preamble and index entry and passes with `acted-on` in both.
