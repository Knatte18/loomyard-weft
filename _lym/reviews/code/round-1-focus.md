---
round: 1
focus:
  - "internal/areaengine/ruleset.go, grants.yaml, internal/hubgeom/areaboot.go: does the rule list hold every grant the amended entry names (the former tenter defaults included), does each access match its intent, and does any rule reach lym's per-user config directory or another host input?"
  - "internal/areaengine/launcher_linux.go, supervisor_linux.go, attach_linux.go, protocol.go, internal/areacli/attach.go: is the launcher and every attach client restricted before it runs or starts anything, and does every failure to receive or apply rules (empty list included) refuse rather than run unconfined?"
  - "internal/areacli/configarea.go, internal/areaengine/grantsfile.go, config.go: can a session inside an area widen the next start's grants by any route (config verbs, --hub-path, environment that moves the user config directory, symlinks, a grant covering the grants file or its directory), and does a bad or partial write leave the file sound?"
  - "internal/areacli/start.go, show.go, guard.go, hub.go, inside.go, geometry.go: after the CheckConfinement refusal is lifted, do the start checks and each refusal's way forward hold, including from a --hub-path caller outside the hub?"
  - "internal/areacli/area_test.go and probe_linux_test.go against TestArea at 662f724f2^: does the restored test cover the flows the entry lists, which assertions are dropped or widened, and does the change description's statement that parts of it are confirmed only by a run on a capable kernel leave behaviour unverified?"
  - "docs/overview.md, docs/area-contract.md, README.md, pattern/ and package docs: do they match the code as the diff leaves it, the two items under 'Docs left behind' included?"
  - "_lym/landing/summary.md Merge danger: check the two-way call and the 'area' blast radius against the retired area.grants key, the new grants file and the config verb changes."
---
Seeded from the decision record, the commit messages, the diff stat and the change description.
The diff itself has not been reviewed.
