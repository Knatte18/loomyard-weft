```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff forces outside the lines it touches.

Per change, the set I found and whether it is covered:

- **Pick rule ("most quota left" → "quota would go unused first").** Covered in beamsetting, claudecli `account set` Long, dobbyengine `template.yaml`, claudeengine `template.yaml`, `accountrow.go`, `accountswitch.go`, `doc.go` and `docs/reference/claude-accounts.md`.
  - Not covered: the claudecli `account show` Long, `internal/claudecli/cli.go:144-147`. It still says "its quota use".
- **`ShowAccounts` output.** It now prints the fastest-expiring window in place of "% used", plus a last pick line.
  - Covered: its doc comment, the docs reference and the `ShowAccounts` test.
  - Not covered: the `show` help in `cli.go:144-147`. It still names "quota use", does not mention the pick line, and says "It writes nothing".
- **Account verbs and launch now migrate first (`loadAccountConfig`), so they write the machine file.**
  - Covered: claudeengine `doc.go` and the docs reference.
  - Not covered: the `ShowAccounts` doc comment still says it "writes nothing" (`accountverbs.go`, around line 78). The `show` help says "It writes nothing" (`cli.go:147`).
  - The boardcli `CheckAccountNumber` caller (`internal/boardcli/cli.go:98`) passes `Worktree{}`, so a migration it triggers seeds no usage. That belongs to the correctness lens; I only note the caller here.
- **`AccountKeeper` interface gains `AccountOverview`.** The only implementer is `*Claude` (grep found no other `PickAccount` or `RecordStatusLine` implementer). `shuttleengines` and the hubgeom caller are covered.
- **`HubSettings` gains `Farm` and `Accounts`; the README's loose line becomes a table.**
  - Covered: boardengine `doc.go`, hubgeom `doc.go` and the hubgeom tests. The boardengine tests held no assertion on the old line (grep found none).
  - Not covered: `docs/overview.md:508-511` still describes the Settings section as "under them the hub's gate slots, default recipe and default run profiles". It names neither the farm, the account rows, the pick row nor the warning row.
- **`BoardSettingKeys` adds `gate.farm`.** `configcli` `touchesBoardSetting` (`configcli.go:829`) picks it up through the shown top-level key "farm". The hubgeom `doc.go` line names `gate.farm`. Covered.
- **`usageWindow` gains `read_at`.** Covered by the merge, `parseStatusLine` and the `RecordStatusLine` test fixtures.
- **Retired-key warning text factored into `retiredAccountKeysText`.** It is reused in `AccountOverview` and the test asserts it. Covered.
- **Repository rules:**
  - PATTERN-config-key-names is violated by the new migrate warning.
  - PATTERN-config-layers is violated by the migration's raw read of the layer file, and by a key move done outside `hubreconcile` with no `Pattern-Departure:` trailer.
  - Commit messages: the one `Root-Cause:` trailer names a defect the diff removes. No departure trailers.
  - Declared PATTERN changes: none declared, none needed.

Findings:

1. **BLOCKING · design** · `internal/shuttleengine/claudeengine/accountmigrate.go:161`
   The new warning names the key as the literal "the retired claude.accounts list", not through `keyName(retiredAccountsKey)`. That breaks PATTERN-config-key-names: a key named in a message must be rendered by `configengine`'s key-name helper from named constants. The Info line at `accountmigrate.go:236` does use `keyName`.
2. **BLOCKING · design** · `internal/shuttleengine/claudeengine/accountmigrate.go:189-199`
   `migrateRetiredAccounts` reads the machine layer file itself with `os.ReadFile(path)` and `yaml.Unmarshal`. PATTERN-config-layers says "Only `internal/configengine` reads or stacks a module's layer files" (`pattern/PATTERN-config-layers.md`, Layers rule). `heldRetiredAccountKeys` in the same diff (`accountconfig.go:35-55`) reads the same file through `configengine.Layers`.
3. **BLOCKING · design** · `internal/shuttleengine/claudeengine/accountmigrate.go:175-240`, with commit `d82446856`
   The migration moves the retired `claude.accounts` into `claude.registered_accounts` and removes both retired keys inside an engine's load path. PATTERN-config-layers says "a key move [ships] a move table, both run by `hubreconcile`" (Config reinterpretation rule). No commit in the range carries a `Pattern-Departure:` trailer, and the summary's "Design decisions" reason is not a trailer.
4. **MEDIUM · consistency** · `internal/claudecli/cli.go:144-147`
   The `lym claude account show` help is stale. It says "its quota use", which the report no longer prints. It omits the closing line naming the account a new `auto` worktree gets, and why. It says "It writes nothing", but `show` now migrates the machine file through `loadAccountConfig`.
5. **LOW · consistency** · `internal/shuttleengine/claudeengine/accountverbs.go` (the `ShowAccounts` doc comment, around line 78)
   It still reads "and writes nothing", though `ShowAccounts` now calls `c.loadAccountConfig()`, which can rewrite the machine file and the usage records.
6. **LOW · consistency** · `docs/overview.md:508-511`
   The README Settings description still lists only the gate slots, default recipe and default run profiles under the table. It omits the new farm, account, pick and warning rows that `docs/reference/claude-accounts.md` and boardengine `doc.go` now describe.

Tool calls:
1. grep for stale "most quota left" or "quota use" wording, other `AccountKeeper` implementers, and files naming the README's loose-line labels. The context held only the diff's own files.
2. Read the claudecli `show` help, docs describing the hub settings line, and `BoardSettingKeys` tests or docs. The `show` help text and docs outside the diff were not in context.
3. grep `docs/` for descriptions of the Settings section, to find every doc of the README layout.
4. Read `docs/overview.md`'s Settings paragraph, which call 3 located.

I created no throwaway repositories.
