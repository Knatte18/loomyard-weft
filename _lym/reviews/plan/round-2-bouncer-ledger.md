---
round: 2
ledger:
    - key: relay-supervisor-import-cycle
      rounds:
        - 1
      status: resolved
    - key: lymtemp-no-run-dir-creator
      rounds:
        - 1
      status: resolved
    - key: in-area-slack-readers-unconverted
      rounds:
        - 1
      status: resolved
    - key: slackengine-reads-config-layers
      rounds:
        - 1
      status: resolved
    - key: area-root-cwd-refusal-inside-area
      rounds:
        - 1
      status: resolved
    - key: relay-hub-reads-guarded-at-four-sites
      rounds:
        - 1
      status: resolved
    - key: creel-spawn-refusal-reachable
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: claude-usage-hub-walk-under-area-hubs
      rounds:
        - 1
      status: resolved
    - key: run-area-capped-drops-killed
      rounds:
        - 1
      status: resolved
    - key: creel-hubs-raw-dial
      rounds:
        - 1
      status: resolved
    - key: overview-names-leaf-importers
      rounds:
        - 1
      status: resolved
    - key: scope-cpu-weight-unexported
      rounds:
        - 1
      status: resolved
    - key: card17-cross-hub-creel-claim
      rounds:
        - 1
      status: resolved
    - key: pattern-backgrounds-stale-after-attach
      rounds:
        - 1
      status: resolved
    - key: relay-rootcheck-exemption-unreachable
      rounds:
        - 1
      status: resolved
    - key: card1-repins-openroot-checks
      rounds:
        - 1
      status: resolved
    - key: dirs-opener-nillegal-missing
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
---
Round 1's sixteen findings are all answered except `creel-spawn-refusal-reachable`.
Its fix rested on a false fact: `hubDirectory.Startable` already keeps the outbound worker's spawn nil for a registry-listed area hub, so card 18's named input never reaches the refusal.
Round 2 carries it as F17, MEDIUM `consistency`.

Round 2 adds `dirs-opener-nillegal-missing` (F18, BLOCKING): card 22's new `Dirs` opener field needs an `envkit.nilLegal` row, and no card target edits it.
