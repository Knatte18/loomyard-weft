# Relevant files

- `internal/testkit/tmuxrec/tmuxrec.go` `Call`, `Recording`, `Source`, `Bindings`, `Replay`, `Replay.Outside`, `Replay.Remaining` — the tmux recording format and answer rule llmrec builds on
- `internal/testkit/tmuxrec/session.go` `Session`, `PlaySession`, `PlayOutside`, `newSession` — the replayed session world llmrec's world mirrors, today over a shuttlefake engine
- `internal/landingshed/prreview_session_test.go` `prSessionWorld`, `countedSessions` — a row's seams pointed at a replayed session world, with a passing wrapper
- `internal/shuttleengines/shuttleengines.go` `New`, `NewWithSeams`, `LaunchSeams` — the one entry point that builds engines with caller seams
- `pattern/PATTERN-test-stand-ins.md` — the rule the stand-in meets and whose background names it
- `pattern/PATTERN-test-isolation.md` — the testkit import bans the os/exec exemption amends
- `pattern/PATTERN-shuttle-provider-seam.md` — the concrete-engine import rule and the NewWithSeams caller sentence
- `pattern/PATTERN-test-speed.md` — tier definitions and the llmkit rule for tier3
- `docs/research/no-fake-other-modules.md` — the inventory that says the LLM stand-in does not exist yet
