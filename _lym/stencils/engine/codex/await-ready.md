<!-- This is the Codex engine's copy of the await-ready engine block:
     how a session runs a wait command that answers `ready: false` until what it waits for is there.
     A stencil names the command and pulls the block in right after it with {{template "engine-await-ready"}}.
     internal/stencilstore reads it for the launch's engine.
     It declares no marker.
lym-stencil: sha256=574b011806d73f9119ed90b1a83b3dfacacd01daa1e7a19fc72f9942049c3757 build=47abf96d228305f5459b16602b6a8fa83878b4c5 time=2026-12-18T13:19:14Z -->
in the foreground with the shell command timeout set to 3600000 milliseconds.
While it answers `ready: false`, run it again in a turn that does nothing else, until it answers `ready: true`.
