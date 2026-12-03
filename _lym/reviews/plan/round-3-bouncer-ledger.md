---
round: 3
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
        - 3
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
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
    - key: card22-watch-mkdirall-through-links
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
---
Round 1's findings are resolved except `creel-spawn-refusal-reachable`.
Round 3 carries it as F17c, MEDIUM `consistency`: card 18 says `creelcli.hubGeometry` stops the outbound worker, but the worker builds its geometry through `hubDirectory.Geometry`, so the real reaching input is an area hub no registry entry lists yet.
The review's fix is prose-only, so it is `mechanical`.

`dirs-opener-nillegal-missing` (F18) is resolved: card 22 now lists the `envkit#nilLegal` row.

Round 3 adds `card22-watch-mkdirall-through-links` (F19, BLOCKING, `scope`): card 22 routes the forwarding directory's open through `OpenBeneath` but leaves the `os.MkdirAll` at `internal/slackengine/relay.go:586` and the path-based watch following links under the hub root.
Its fix changes the watch's contract to a held descriptor and a `/proc/self/fd/<n>` path, so it is `design-wrong`.
