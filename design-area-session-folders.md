# Each session reads and writes only the folders its role needs

`area-session-folders` · Note · feature, cwd, shuttle

## Seen (operator, 2026-12-05)

In time every lym session runs inside Landlock.
The point is the filesystem: an agent reaches, for reading as well as writing, only the folders it is allowed, such as its own repository.
The `closed-area` record has one domain per hub (D1), so every agent of a hub can read every worktree of that hub.

## Idea

Narrow each session below the hub's domain to the folders its role needs:
its own pair, the Bolt checkout parts it reads, its account directory, and the toolchains.
The design names each folder per role, and how a narrower domain per session sits with D1's one domain per hub.
