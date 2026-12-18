<!-- This is the Claude engine's copy of the await-ready engine block:
     how a session runs a wait command that answers `ready: false` until what it waits for is there.
     A stencil names the command and pulls the block in right after it with {{template "engine-await-ready"}}.
     internal/stencilstore reads it for the launch's engine.
     It declares no marker.
lym-stencil: sha256=08009fbaf343ff26101eaf68bb19d0002cd6d12948535643a8358b02db5de076 build=47abf96d228305f5459b16602b6a8fa83878b4c5 time=2026-12-18T13:19:14Z -->
in the foreground with the Bash tool's `timeout` at 3600000.
While it answers `ready: false`, run it again in a turn that does nothing else, until it answers `ready: true`.
