---
round: 1
focus:
  - "internal/farmserve/peerruns.go, serve.go, scheduler.go: is the status record written at every peer-run change (start, finish, slot change), with sending machine, hub, tier, slot, start time and expected duration as D8 lists, and is the directory made with the mode D8 names per mode (0755 farm-user via setup script, 0700 own-user made at server start) and masked from every runner?"
  - "cmd/lym/farmwatch.go and internal/viewcli/farm.go: does `lym farm watch` render one row per run with elapsed against expected duration, refresh at most once a second, and share the reader with hubview rather than duplicating the render? Does the tier0 test pin both the watch rows and the gate-runs rows labelled by sending machine and hub?"
  - "internal/hubview (gateruns.go, farm.go, templates, hub.go): are peer runs one group labelled by machine and hub, separate from the hub's own runs, and does the farm panel list the D1 record's peers beside farm machines? Check empty, missing-record and malformed-record paths."
  - "internal/peerengine/setup.go and internal/gatecli/farmssh.go: does the peer setup script make the status directory (farm-user mode) and, only on a farm-only machine, keep a `lym farm watch` window beside the `lymfarm SSH` window? Do the directory names come from lymdirs and agree with what the writer uses?"
  - "internal/farmlisten/release.go, accept.go, farmserve/installedrelease.go, update.go: do release frames travel over peer links in both directions, including through a peer that holds the release; does a peer of a different build take no runs; does PATTERN-lym-release hold (only verified, newer, probed-first releases install, no new channel)? Does the tier1 test cover the direction away from the deploying machine and actually exercise the changed path?"
  - "docs/gate-farm.md against D10's list (approval on both sides, the offer, hub keys, `gate.farm.peers`, serving limits, forced-command logins, peer setup script, runner-dials link, own-user mode and subordinate ids, keep-off, watch window): is each item present and accurate against the code in this diff? Also docs/hub-view.md and docs/overview.md consistency."
  - "Glossary: D10 asks for a **peer** line and a new **farm** line in internal/heddleengine/glossary.md and a **peer** line in glossary-core.md. The diff touches only glossary-core.md; check whether glossary.md already holds both lines or the work is missing."
  - "pattern/ edits (cli-cobra, daemon-wakeups, gate-farm, lym-files, lym-release): do they match the declared PATTERN changes and the code, and does the constraint that D5's relay carries farmwire only still hold?"
  - "Comment conventions, package doc.go updates, and the repo's own rules across changed Go files; commit messages and any departures from the decision record."
---

Seed focus for round 1, derived from the decision record's D8 to D10 and the diff stat. The OSL46 userns gap is ruled and not raised.
