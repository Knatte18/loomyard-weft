---
round: 1
focus:
  - "internal/areaengine/ruleset.go and docs/area-contract.md: the entry asks for write on each Claude config directory and file lym's accounts use (~/.claude, ~/.claude-account<n>, ~/.claude.json); commit cf592f2ed says no user Claude config directory is granted. Settle whether the diff licenses that narrowing or leaves a required grant out."
  - "internal/areaengine/ruleset.go: the entry asks for write on any other lym state path a beam start, a run's start and its landing write outside the hub. Settle whether the diff shows that code-path search was done and whether a path such as the registry lock named in the entry is granted."
  - "internal/areaengine/ruleset.go, env.go: the ssh grants (read on known_hosts, connect on the socket SSH_AUTH_SOCK names). Settle the behaviour when SSH_AUTH_SOCK is unset, empty or relative, and that no private key or wider ~/.ssh path is readable."
  - "cmd/lym/main.go, internal/areacli/guard.go, internal/shortcutcli/shortcut.go: the host-shell exemption for shortcuts. Settle that lym s runs only the exempt argvs, starts the beam inside the area then attaches, and that a shortcut with a non-exempt argv is still refused with correct output and exit status."
  - "internal/areacli/guard.go and the refusal text: settle that the way forward names verbs a host shell can run, and that no previously refused command became allowed."
  - "internal/areacli/geometry.go: the 65-line change. Settle that the geometry change is licensed by the entry and keeps existing area behaviour for the hub's other paths."
  - "Tests: the entry asks for a test that boots an area on a temp hub and runs a beam start's account reservation and an ssh known_hosts read inside it. Settle whether any added test does that, or only checks the ruleset's contents, and apply the test-economy rules to the new tests."
  - "Commit messages: check the Root-Cause trailer on cf592f2ed names the defect the fix removes, and that the claims in the message match the diff."
  - "docs/area-contract.md, docs/overview.md, README.md: settle that each derived grant is listed, that the docs name no tooling that wrote the change, and that the change description's merge-danger door and blast radius cover a widened sandbox grant."
---

The decision record holds the board entry alone under `## Goal`; its other sections are empty, so the entry is the measuring stick.
