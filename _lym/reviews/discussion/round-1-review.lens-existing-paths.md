```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced what each decision meets in the code that already runs.

**Paths traced, per decision**
- D4, the `machine` block in `languages.yaml`, meets `langtable.Parse` with `KnownFields(true)` (`internal/langtable/langtable.go:670-672`). Survives: the parser gains the key in the same change, and every reader parses the table embedded in its own binary, the farm server's `farmserve/language.go` included.
- D4, the `none` row's empty list beside its `farm_from: go` (`langtable.go:707-713`, `:781`). Survives: the machine block is independent of `farm_from`.
- D4, sharing `debianPackagePattern` (`internal/gatecli/farmssh.go:142`) into `langtable`. Survives: it uses `regexp`, which is stdlib, and `langtable` imports stdlib and yaml alone.
- D5, prime gate config load through `gateslot.LoadConfig` (`internal/gateslot/config.go:341`), with `Scoper` checked against the table (`:492-493`).
  - Survives: a row this binary lacks fails the load, and D5's warning path covers that.
  - Survives: reinterpretations (`gateslot/reinterpret.go`) run under `hubreconcile`, not at load, so the read writes nothing.
- D5, `gate.farm.toolchains` names, validated only against duplicates (`config.go:521-524`). Not an existing-path break; left to the other lenses.
- D6, Claude accounts read through `AccountKeeper.RegisteredAccounts`, as `machinecli/cli.go:143-157` already does.
  - Breaks: the existing `RegisteredAccount.LoggedIn` field already gives the login state (F2).
  - Breaks: an empty registry yields no item (F1).
- D6, the first registry read on a machine with no registry file seeds and writes it (`claudeengine/accountregistry.go:79-97`, `:101-109`). Survives, though D1's statement of what the verb writes says nothing of it (F3).
- D6, token reader and githubclient token cache. Survives: the record states the cache write.
- D1/D2, the `--language` flag and the terminal check. No existing path writes or reads them; nothing to trace.

**Findings**

- **F1 — MEDIUM, design, `decision-record.md` D6 (accounts bullet) and Scope In.**
  - On a fresh machine the registry is empty, so D6 checks no Claude item and reports nothing.
  - Every launch and account verb refuses there: `chosenAccount` answers "no account is registered on this machine; way forward: register one with `lym claude account register &lt;n&gt;`" (`internal/claudecli/machine.go:275-277`).
  - The default `~/.claude` serves only the legacy `default` record (`claudeengine/tentaccount.go:36-38`).
  - The verb can therefore exit zero on the machine it exists for, while the Goal's "logged-in Claude account" need goes unchecked.
  - Fix: D6 reports an empty registry as a missing item naming the register verb.
- **F2 — MEDIUM, design, `decision-record.md` D6 ("a new login-status member of the Claude engine").**
  - The login state already reaches callers outside the engine as `RegisteredAccount.LoggedIn` (`internal/shuttleengine/accountkeeper.go:201-202`).
  - `RegisteredAccounts` fills it from `loggedIn` (`claudeengine/accountregistry.go:306-318`), and `claudecli/machine.go:285-288` already prints it.
  - A new member duplicates an exposed read.
  - Fix: D6 reads `LoggedIn` through `shuttleengines.AccountKeeper`, the route `machinecli/cli.go:143-157` uses. D7's login judge seam wraps that read.
- **F3 — LOW, consistency, `decision-record.md` D1 ("writes no tracked record and no config").**
  - On a machine with no registry file, the first `RegisteredAccounts` call seeds and writes the machine-wide registry from the `~/.claude-account&lt;n&gt;` directories present (`claudeengine/accountregistry.go:88-96`).
  - A registry seeded empty this way is never seeded again (`:88-89`). Account directories added afterwards then need `lym claude account register`.
  - D1 lists what the verb writes, naming the token cache, but not this write.
  - Fix: D1 or D6 states the registry seed and its consequence.

Throwaway repositories created: none.

**Tool calls**
1. `langtable.go` decoder strictness and its `Parse` callers: my context lacked the parser's decode mode.
2. `claudeengine` `registeredNumbers`/`updateRegistry` and `accountContext`: my context lacked the registry read's write path.
3. `gateslot/reinterpret.go` header, `defaultTentAccount` and the config `Load` entry points: needed to see whether a config load writes, and the default-account fallback.
4. `claudeengine` grep for empty-registry and default-account sites, plus the `LoggedIn` field in `accountkeeper.go`: my context lacked the field definition.
5. `tentaccount.go:25-45`: needed to see when the default account is used.
