## Goal

```markdown
## Aim

lym is to support Node and TypeScript hubs as it supports Go, Python and C# ones (operator, 2026-12-11).
lym already has a `typescript` toolchain for the gate farm and reads vitest's JUnit report,
but no hub has run a task on a TypeScript repository.
This trial finds what lym lacks, and files one note per finding; it changes no lym code.

## Setup

- The code repository is the private, empty `https://github.com/Knatte18/lym-typescript`,
  and its records repository the private, empty `https://github.com/Knatte18/lym-typescript-weft`.
- The writer seeds it from its pane with one small TypeScript project:
  `package.json`, `tsconfig.json`, two or three modules under `src/` and vitest tests beside them,
  a committed `.gitignore` holding `node_modules/` and the build output,
  and pushes it to `main`.
  Only what would show that lym was used goes in `.git/info/exclude` (operator, 2026-12-11).
- The writer wires a sandbox hub with shortname `ts` beside the other sandbox hubs under `~/Code`,
  with `lym fabric clone --shortname ts <weft-url> <warp-url>`.
  Its PR review is off, and its gate tiers run vitest.
- Node 22 and npm are on neve since 2026-12-11.

## The trial

- Cap: one task on the `ts` board, one darn run with profile `light`, the hub's default models and efforts, no repeat.
  The task is a small feature with a test, such as one new function in `src/`.
- The writer starts the run from its pane with `lym` in the `ts` hub's prime and drives it to its landing or its first stop it cannot settle.
  It may run `npm install` and `npx vitest` in the `ts` repository's worktrees; every other rule and shell guard of the writer holds.
- The writer records each place lym fails, falls back or needs a hand step:
  gate tiers, test reach and red-first, drift, `node_modules` in task worktrees, the gate farm's `typescript` toolchain, and Finalize.

## Report

The writer commits its report under `docs/research/`, naming what it ran, what it saw, and the note it filed for each finding.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): The orch wires and starts the ts hub

Decision: The orch ran the clone, the config and the task filing and start from ts-hub-commands.md, since the task session may not clone a hub outside its sandbox. Their output is in .scratch/ts-step1.log, ts-step2.log and ts-step3.log. The writer watches the ts run read-only, runs npm and vitest in its worktrees, and writes the report and notes.

Rationale: lym refuses lym fabric clone, hub config writes and task creation on another board from a task session; the trial's aim is unchanged.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
