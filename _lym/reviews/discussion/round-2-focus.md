---
round: 2
exclude_lenses: []
focus:
  - "In decision-record.md, the farm's offer rule and the listener's install condition and step order (lymfarm, lym, plugins): does every partial or interrupted install get offered and finished, does a matching machine settle with no further rename or listener restart, including with a plugin that is not installed (tools/deploy/main.go syncPlugins) or one already mirrored, and is a release the farm refused ever pushed again?"
  - "In decision-record.md, every path that can put a lymfarm on the farm once it holds a release: update frames, the per-hub start script a pre-change hub rewrites (internal/gatecli/farmssh.go, internal/gatecli/pair.go startScriptRun), restorePrevious in internal/farmserve/update.go and the script's fallback to the previous binary. Which of these can still run a build that is no verified release, and what bounds it?"
  - "In decision-record.md, the signing and pinning rules: who may create a release key, which key a machine holding both a key and a pin trusts, how lym gate farm start --repin reaches the farm, which connection may set the pin, what it does to the stored release, serials and refused records, and what happens to the serial when the deploy machine's release directory is lost."
  - "In decision-record.md, the deploy's start of the farm listener against startFarmListener in internal/gatecli/pair.go, and the install targets against internal/selfexec/binary.go: does a release reach the farm right after a signed deploy, and can a dev-stamped listener install or push anything?"
  - "In decision-record.md, the statically linked lym and the receiving machine OSL46: is each fact the design rests on recorded with a result that reaches it, including the cgo tree-sitter parse on an older userland and the platform named by the board entry tenting-na-without-landlock?"
---

No lens is excluded: each lens that ran this round reported a finding at MEDIUM or worse.
