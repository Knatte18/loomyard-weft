# Stop npx fetching strangers in a TypeScript hub's agent sessions

A freshly created worktree on a TypeScript hub holds no `node_modules` until the shared build step installs the lock.
An agent session that ran `npx tsc --noEmit` there had npx download and run the unrelated registry package `tsc@2.0.4`,
which printed that it is not the TypeScript compiler.
The session got no type check, and it ran a package nobody chose.

## What changes

- **Language rows gain a `session` group.**
  `session.settings` lists `NAME=value` environment entries every agent session of a hub of the row exports.
  `internal/langtable` parses it into `Row.Session.Settings` and refuses an entry that is not `NAME=value` or a name given twice.
- **The typescript row sets `npm_config_yes=false`.**
  With it, npx refuses a package the project does not hold and names it, instead of fetching whatever registry package bears the name.
  A locally installed tool such as `tsc` or `vitest` runs as before,
  so the TypeScript build step and test commands are unaffected once `node_modules` exists.
- **Strand panes export the row's settings.**
  `hubgeom`'s pane env now loads the hub's language row through the gate config and lays the env module's `env.vars`, machine override included, over the row's settings.
  A hub value of the same name wins, so an operator can turn the setting back.
  `hubgeom.EnvEntries`, which gives a command outside a pane what an agent in one sees, returns the same merged set.
  A hub whose gate config is not yet written names no row and adds nothing.
- **Docs.** `docs/languages.md` documents the session group,
  `docs/typescript-hub.md` says what the setting does in a fresh worktree,
  and the TypeScript hub trial study's preamble and index entry record that its `node_modules` finding was acted on.

## Design decisions

- **The npm setting, not an install up front.**
  The finding weighed three fixes: install at worktree creation, run the build step before the first writing session,
  or give sessions an npm setting that stops npx from installing.
  Worktree creation belongs to fabric, which knows nothing of languages and runs no package manager,
  and running the build step before a session would need a new pipeline step holding a build slot, with its own failure handling for a broken base.
  The setting closes the hazard, running a package nobody chose, with a row fact and no new step.
  It does not give the session a type check before its first build:
  `npx tsc` now fails naming the missing package, and the build step, which installs the lock and type checks, remains the way a session checks its work.
- **A row fact, read through the hub's gate config.**
  The setting differs by language, so it lives in the language table, and the pane env reads the row through the gate config load as every other per-hub consumer does.
- **The env module wins over the row.**
  The row supplies a default; `env.vars` stays the operator's word on what panes export.
- **A gate config that fails to load fails the pane env read.**
  Only an absent gate config is read as no row.
  Any other load error is returned, so reed launches the strand without hub variables and logs why, as it already does for an env module that fails to load.

## Tests

- `TestShipped_SessionSettingsOfEachRow` pins that only the typescript row exports a setting, `npm_config_yes=false`.
- `TestParse_RefusesAMalformedTable` gains rows for a session setting with no name, with no value and named twice.
- `TestGeometryOverRealHub`'s env step now sets the hub's scoper to typescript and checks that the pane env carries `npm_config_yes=false` under the env module,
  and that an `env.vars` value of the same name replaces it.

## Merge danger

**Door:** two-way
**Blast radius:** sessions
