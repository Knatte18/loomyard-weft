---
round: 2
focus:
  - "internal/tenting/tenting.go (forAgent, the PlaceholderTmpdir branch) with internal/tenting/agentpolicy/grants.yaml: for a code run started inside a tent, which directory becomes the nested TMPDIR, and do both the outer and the nested start grant execute there, so that go test can run the binaries it links under it? Does any test execute a program from that TMPDIR through a real nested start?"
  - "internal/claudecli/machine.go (operatorLaunchInTenter): what happens when lym claude run is called inside a tent with tenting switched on, and can the started session reach the directory its CLAUDE_CONFIG_DIR names? Check every other caller that resolves a confinement through AgentConfinement for the same question."
  - "docs/overview.md, docs/research/README.md, docs/research/area-trial-lyt.md, internal/shuttleengine/doc.go, internal/tenting/tenting.go and _lym/landing/summary.md: do the statements about what nested code can reach of the agent's account match the code, given that a nested start uses the outer start's proxy, whose anthropic route adds the account's real token to each request?"
  - "internal/tenting/agentpolicy/grants.yaml (the header and the bolt-tenter comment) and _lym/landing/summary.md: under which kind of lym tenter approve approval, standing or ordinary, does a nested start succeed, and does the text tell a hub to use that one?"
  - "internal/tenting/tenting.go (emptyAccountDir): can the code of one start leave a file or link in the stand-in account directory that a later start of the same process meets?"
  - "internal/shuttleengine/claudeengine/doc.go: does the package doc on readying the confined directory match what the code does for a start resolved outside and inside a tent, including the rm-guard directory?"
---
