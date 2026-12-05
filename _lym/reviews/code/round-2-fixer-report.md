---
dispositions:
  - id: F10
    disposition: fixed
---

## Changes

- F10, commit `5e3e37774`: in `docs/research/platform/account-dir-trial-2026-12.md`, section 5 gained four rows after the `MEMORY.md` row.
  They cover `state/hybrid-settings.json`, `mcp-needs-auth-cache.json`, `policy-limits.json.stamp.json` and `.config.json`;
  `state/mcp-discover-verdicts.json`; `ide/`; and `dev-mods/<session>`.
  Each row says `yes` for replace or remove and `not tried` for load.
  Section 1's config-directory row names `ide/` and `dev-mods/<session>` as absent.
  The leaves-open item for `keybindings.json` and `themes/` names the new paths too.
- Self-check fixes, in the commit after it: the leaves-open bullet is wrapped under 120 characters,
  and it now says session 6 also looked up other absent state, cache, job and plugin-registry paths, none planted.

F11 is a `decision`-class finding held by the parent and is not covered here.
No test changed, so no red-check applies.

## Self-check

- fix-code-correctness: no report content beyond "no findings".
- fix-consistency, LOW: leaves-open bullet line over 120 characters. Fixed.
- fix-proposal, LOW: same line-length finding as fix-consistency. Fixed, merged.
- fix-affected-set, MEDIUM: further absent config-directory paths looked up by session 6 have no row.
  Fixed differently: a catch-all sentence in the leaves-open list that names the groups, not a row per path,
  since a per-path list would pin the digest's current contents.

## Disputed

None.

## Deferred

None.

## Rulings

None.
