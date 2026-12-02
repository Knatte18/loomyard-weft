```yaml
lens: code-affected-set
outcome: reported
```

## code-affected-set — what each change reaches and whether the diff covered it

- **Allowed account values (`default`/`auto`/number → `auto`/letter, with legacy forms still read).**
  - Covered: the claude-accounts reference doc, the glossary line, the boardcli help text, the claudecli long help, the boardengine and dobbyengine `doc.go` files, the dobbyengine template, the doc comments of `boardengine.Task.Account`, `ListedAccount` and `LookupAccount`, and `HeldAccount`.
  - Not covered:
    - `README.md:121`
    - `internal/shuttleengine/worktree.go:35` (`WorktreeAccount.Value`)
    - `internal/dobbyengine/config.go:180` (`LoadConfig` doc)
    - `internal/boardengine/beammodes.go:44` (`BeamMode.Account` doc)
- **`CheckAccountNumber` renamed to `CheckAccountValue(value, requireRegistered)`.** The interface, the claudeengine implementation and the boardcli wiring are updated. A grep finds no remaining reference. Covered.
- **`HeldAccount.Account` replaced by `Pick AccountPick`.** The only consumer is `boardcli/accountlisting.go`, which the diff updates. Covered.
- **New methods `ResolveAccount` and `HubLetters` on `AccountKeeper`.** Callers are `claudecli/machine.go` and `hubgeom/accountletters.go`, and claudeengine implements both. No other `AccountKeeper` implementer turned up in the search. Covered.
- **Listing cell `runs on <n>` → `runs on <letter> (number <n>)`.** The boardcli doc, the reference doc and the listing integration test are updated. Covered.
- **New claude.yaml keys `account_letters` and `account_numbers`.** Template, `ConfigSpec` classification, `ConfigOpenMaps` and the claudeengine doc are updated. Covered.
- **Template default of `beam.account` → `auto`.** The template, the hubgeom beam-mode integration tests and the dobbyengine lookup test are updated. Covered.
- **Module name `claude` for the letter list.** `beamsetting.AccountLettersModule = "claude"` adds a second declaration of the module name that `claudeengine` already declares as `configModule` (`keynames.go:8`). See finding 2.
- **Status line naming `default`.** The `RecordStatusLine` doc at `accountverbs.go:291` still says `default` is "for the default login". The opening line of the same comment, which the diff changed, calls it a legacy name. Minor; covered by finding 1's method fix.
- **Specs, stencils and skills (`contracts/`, `plugins/`).** No hit for `beam.account`, `account_letters` or `lym claude account set|login|run`. Nothing to cover.
- **`PATTERN.md` and `pattern/`.** No account entry; this directive declares no PATTERN changes. Nothing to land.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range. None is required: this is no bug fix, and no test that exists at the base had a check loosened.

## Findings

1. **LOW · consistency · `README.md:121`** (also `internal/shuttleengine/worktree.go:35`, `internal/dobbyengine/config.go:180`, `internal/boardengine/beammodes.go:44`, `internal/shuttleengine/claudeengine/accountverbs.go:291`)
   - Summary: docs and doc comments outside the changed lines still describe an account value as `default`, `auto` or an account number, and `default` as the machine's login.
   - Evidence:
     - `README.md:121` says "`default`, `auto` or an account number".
     - `worktree.go:35` says "Value is `default`, `auto` or an account number in decimal". `LookupAccount` now answers `auto` or a letter.
     - `dobbyengine/config.go:180` says "beam.account takes default, auto or a positive account number".
     - `beammodes.go:44` says "default, auto or an account number".
     - `accountverbs.go:291` says "`default` for the default login".
   - Fix: reword each to `auto` or a hub letter, with legacy `default` and 1–26 read as `auto` and as a letter, and drop "default login" from `RecordStatusLine`'s doc.

2. **BLOCKING · consistency · `internal/beamsetting/beamsetting.go`** (`AccountLettersModule`)
   - Summary: PATTERN-code-conventions says a name that can go stale is one named constant, but the claude config module name is now declared twice.
   - Evidence:
     - `claudeengine/keynames.go:8` has `const configModule = "claude"`; `claudeengine/config.go:71` sets `Name: "claude"`.
     - The diff adds `AccountLettersModule = "claude"` in beamsetting.
     - `hubgeom.HubConfigChecks` keys on that new constant, and `configcli.checkHubModule` matches it against `module.Name`. If the module is renamed, the letter-list check silently stops running and no test notices.
   - Fix: give the hub check one source for the module name, so it cannot drift from the module's own name. Since beamsetting may not import the engine, either have `configreg` or `shuttleengines` supply the engine's module name to hubgeom, or make claudeengine derive its `configModule` from the beamsetting constant.

Tool calls:
1. Grep of docs, specs, code and templates for stale account-value wording: the manifest covered only the diff's own files.
2. Read of the stale sites (`README.md`, `worktree.go`, `dobbyengine/config.go`, `beammodes.go`, `accountverbs.go`) and a grep of `contracts/`, `plugins/` and `PATTERN.md`: needed to confirm the hits and cover the rule documents.
3. Grep of `docs/`, `heddleengine` and `contracts/` for other account-field wording, and of claudeengine for its module-name constant: needed for the duplicate-constant check.

No throwaway repositories created.
