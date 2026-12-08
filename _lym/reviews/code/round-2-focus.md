---
round: 2
focus:
  - "docs/research/platform/area-access-probes-2026-12.md and docs/research/platform/landlock-abi9-kernel-2026-11-30.md, with their index entries in docs/research/README.md: do the preamble outcomes and index entries still describe `lym area session`, the ABI 9 ruleset or the attach client's restriction as standing, though the diff removes them, as PATTERN-research-preamble requires the same change to update?"
  - "internal/areacli/guard.go `HubRefusal` and cmd/lym/areahubrefusal_integration_test.go: does the refusal's way forward name only steps that work now that `lym s`, `lym beam start`, `lym reed attach` and `lym area start` refuse until lym calls tenter?"
  - "docs/overview.md area section and its tree row of hidden `lym area` verbs: does any sentence still say a host `lym beam start` starts the area and `lym reed attach` attaches, or list the removed `session` verb, contradicting the section's own statement that every area start refuses until tenter?"
  - "docs/area-contract.md against docs/overview.md's pointers into it: does the contract still carry the non-Landlock behaviour lym keeps, namely the first-boot login walk, the zsh and fish startup-file sentences, the `LYM_STATE_HOME` launch rule and the rule that other `LYM_` variables reach the area only through `env_keep`, and does every overview sentence citing the contract hold?"
  - "internal/hubgeom/areaboot.go `areaBoot` and `RefuseSpawnOutsideArea`: when `IsAreaHub` holds only because a process of the area still runs while the area file is gone or `area.enabled` is off, does the refusal name a way forward that works there, such as `lym area stop`?"
---

Each entry names a site and a question; none caps severity or pre-states a verdict.
