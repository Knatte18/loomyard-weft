---
round: 1
focus:
  - "Agent-cache link safety across the three consumers: trace internal/tenting/agentcache.go (ensureBeneath, createHubAgentCache) against readyHome in internal/shuttleengine/codexengine/codexengine.go, which resolves the cache path with EvalSymlinks and adds the result as a writable root. Settle whether every path to a Codex launch (Prepare, OpenLaunch, a revival) refuses a linked or non-directory cache before those roots take effect, and whether Codex gets the cache under the same condition D4 names (tenting on, folder exists)."
  - "Who else reaches the start resolution: find every caller of tenting.ForAgent, shuttleengine.AgentConfinement, tentConfinement and CreateAgentCache. Settle whether each carries the operator-approval mark where D13 and D4 ask for it, and whether refusing a policy without agent_cache blocks any path that should still work, the operator's approve and check verbs included."
  - "Tent settings precedence (D5): for every way a tented program is started (a pane line through Confinement.LineWithEnv, an argv or exec start, a host-started code run, a nested one, a gate tier with its own env entry), settle whether the tent value wins over a session setting or caller env of the same name, and whether an untented process gets none."
  - "PATH building (D6): read internal/tenting/resolvedpath.go, paneline.go and sessionPath, revivalPath and codeRunPath in internal/shuttleengine/tentaccount.go. Settle the git shim's position, what an empty resolved PATH produces in a launch line, and whether a revival takes anything of the reviving process's PATH."
  - "Tenter's refusal texts: the card 3 rows inject opaque errors by ruling, so compare requiredLayerLine and missingLayerLine in internal/tenting/missinglayer.go and the way forward chosen in refusedStart against the tenter v0.16.0 source in the module cache."
  - "Policy and npm probe: compare internal/tenting/agentpolicy/grants.yaml with the tenter v0.16.0 lym-agent fixture and with D6, D7, D8, D10 and D11, and settle whether NodeConfigFiles and the read probe cover each granted Node install, including an npmrc that is a link."
  - "Loosened check and tests: judge the Loosened-Check trailer of commit 8825d49ae (the smoke broker test skips on any missing layer), and whether the rewritten rows in tenting_test.go, tenter_test.go, agentpolicy_hub_linux_test.go and machine_test.go still check what their names say, D2's nested-write assertions included."
  - "Docs and comments against the code: check docs/overview.md, docs/tenter-network.md, docs/languages.md, docs/typescript-hub.md, the study preamble and the doc comments for claims the change does not bear out, and for leftover statements about the machine-wide Go caches."
---

Seed focus for round 1.
The entries name the places where the decision record's guarantees span more than one code path, or rest on text or behaviour outside this repository that the tests do not exercise.
None of them is a verdict.
