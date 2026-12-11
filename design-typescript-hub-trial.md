# Trial a darn run on a TypeScript sandbox hub

`typescript-hub-trial` · Note · feature, gate

## Aim

lym is to support Node and TypeScript hubs as it supports Go, Python and C# ones (operator, 2026-12-11).
lym already has a `typescript` toolchain for the gate farm and reads vitest's JUnit report,
but no hub has run a task on a TypeScript repository.

## Idea

A `driver` trial on a sandbox hub for TypeScript only, as `cs` is for C#:
one small TypeScript repository with vitest tests, and one darn run on one small task in it.
The writer records each place lym fails or falls back, such as the gate's tiers, test reach, red-first, drift,
`node_modules` in worktrees and the gate farm, and files one note per finding.
Node and npm are on neve since 2026-12-11.
The sandbox repository's committed `.gitignore` holds `node_modules/`;
only what would show that lym was used goes in `.git/info/exclude` (operator, 2026-12-11).
