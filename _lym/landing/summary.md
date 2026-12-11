# Stop npx fetching strangers in a TypeScript hub's agent sessions

A fresh task worktree on a TypeScript hub holds no `node_modules` until the build step installs the lock.
An agent session that ran `npx tsc --noEmit` there had npx download and run the unrelated registry package `tsc@2.0.4`,
which printed that it is not the TypeScript compiler.
The session got no type check, and it ran a package nobody chose.

## What changes

- **Language rows gain a `session` group.**
  `session.settings` lists `NAME=value` environment entries that every agent session of a hub of the row exports.
  `internal/langtable` parses it into `Row.Session.Settings` and refuses an entry that is not `NAME=value`
  or a name given twice.
- **The `typescript` row sets `npm_config_yes=false` and `npm_config_cache=~/.npm/agent-sessions`.**
  With `yes` off npx fetches no package unasked, but it still runs one an earlier npx left under `_npx` in its cache,
  so sessions use a cache of their own.
  `npx tsc` in a worktree with no `node_modules` then fails with `canceled`, within the bounds below,
  and a locally installed tool such as `tsc` or `vitest` still runs.
  The bounds: npx still runs a `tsc` installed globally, in a `node_modules` of a directory above the worktree,
  fetched earlier into the sessions' cache with `npx --yes`,
  or held under `_npx` of a cache that an `npm_config_cache` in `env.vars` points at.
- **Strand panes export the row's settings.**
  `hubgeom` lays the env module's `env.vars`, machine override included, over the row's settings,
  and expands a setting's leading `~/` to the user's home directory.
  `hubgeom.EnvEntries`, used by commands run outside a pane, returns the same merged set.
  A hub with no gate config yet names no row and adds nothing.
- **Docs.** `docs/languages.md` documents the session group and which child processes the settings reach.
  `docs/typescript-hub.md` says what the settings do and where their bounds lie.
  The TypeScript hub trial study and its index entry record that its `node_modules` finding was acted on.

Costs for a TypeScript hub: the sessions' cache starts empty, so the first install on a machine downloads every package
again, and it replaces a cache location an npmrc file sets.
A bare npx of a tool that only `~/.npm` holds, such as an MCP server started that way, now fails in a session.

## Design decisions

- **npm settings, not an install up front.**
  The alternatives were to install at worktree creation or to run the build step before the first writing session.
  Worktree creation belongs to fabric, which knows nothing of languages and runs no package manager,
  and an early build would be a new pipeline step with its own failure handling for a broken base.
  The settings stop the stranger from running but give no type check before the first build,
  which remains how a session checks its work.
- **A separate npm cache beside `yes=false`.**
  `yes=false` alone ran a stand-in `tsc` seeded into `_npx` on npm 9.2.0,
  and npm has no setting that moves `_npx` apart from the rest of the cache.
- **The env module wins over the row.**
  The row supplies a default, and an operator can override each setting through `env.vars`.
- **A gate config that fails to load drops only the row's settings.**
  The error is logged, and the env module's variables still reach the pane and the rename checks,
  which did not depend on the gate config before.

## Tests

- `TestShipped_SessionSettingsOfEachRow` pins that only the `typescript` row exports settings, and their values.
- `TestParse_RefusesAMalformedTable` covers a session setting with no name, with no value and named twice.
- `TestGeometryOverRealHub` checks that the pane env of a TypeScript hub carries the row's settings, `~/` expanded,
  and that an `env.vars` value of the same name replaces one.

## To check by hand

- **The study's outcome overstates what npx refuses**
  (`docs/research/typescript-hub-trial.md` and its entry in `docs/research/README.md`).
  It says "npx neither fetches unasked a package the project does not hold nor runs one cached outside that cache"
  and states none of the bounds above. Check that this short form is acceptable there.
- **A broken gate config must not strip a pane of the hub's `env.vars`** (`sessionEnv` in `internal/hubgeom/hubgeom.go`).
  The code logs the error and returns the env module's variables, but no test drives that path.
- **npm versions other than 9.2.0** were not tried with the two settings.
- **A session confined by tenter** was not checked for write access to `~/.npm/agent-sessions`.

## Merge danger

**Door:** two-way
**Blast radius:** sessions
