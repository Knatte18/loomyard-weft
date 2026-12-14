---
round: 1
ledger:
    - key: shared-viewcli-hubview-names-repeated-literals
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: layout-name-refusals-never-reach-page
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: open-misreports-refused-hub-cause
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: dead-spawned-server-reported-as-hang
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: open-never-spawns-after-exiting-server
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: misspelt-tile-key-dropped-silently
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: refusal-page-all-hubs-link-dead-end
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: panel-refusal-swap-renames-tab-title
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: handed-hub-prime-resolved-twice
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: tile-column-bound-overflow
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: auth-request-does-not-stamp-idle
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: sketch-comment-stale-layout-urls
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: docs-status-code-omits-unknown-layout-404
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round: 13 findings, all open.

- Gating: repeated shared names between `viewcli` and `hubview` (loopback address and origin, hubs form field, layout page URL), and layout-name refusals that the page never shows.
- `open` command behaviour: misleading cause for a refused hub, a dead server read as a hang, and no spawn after an exiting server.
- Page and config behaviour: a silently dropped tile key, a refusal page with no way to another hub, a tab title replaced by a panel refusal.
- Nits: double prime resolution, column bound overflow, `/auth` not stamping the idle clock, a stale sketch comment and an incomplete status-code sentence.

The review also lists four candidates it rejected: the idle check outside one lock, the kept mode of the state directory and log, `view` in `excludedModules`, and token files outside the credentials directory.
