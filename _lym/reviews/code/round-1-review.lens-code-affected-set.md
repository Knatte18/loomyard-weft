```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each surface the diff changes, I found what reads, asserts or describes it and checked whether the diff leaves it right.

**Affected set per change**

- **New `lym quarry move` verb** (`internal/quarrycli/move.go`, `cli.go`):
  - `cli.go` header and group help: covered.
  - `cli_test.go` `TestCommand_ExactChildSet`: covered.
  - `docs/overview.md:1491-1499`: covered.
  - `pattern/PATTERN-cli-cobra.md:73` package-naming deviation: covered.
  - Read-only shell-guard table `internal/shellguard/readonly.go:31-40`, its comment at lines 23-30, and `internal/shellguard/doc.go:97-99`: **not covered** (F1).
  - Opening of the `docs/overview.md:1482-1483` quarry entry: **not covered** (F2).
  - Header of `internal/quarrycli/verbs_test.go:1-5`: **partly covered** (F4).
  - Other listings of quarry verbs (`contracts/stencils/loom/loom-block-plan-glyphs.md:19`, `tools/sandbox/SANDBOX-CORE-SUITE.md`): each lists only the queries it uses, so nothing there is stale.
- **New `internal/linemove` package**: the overview names it, and the `PATTERN-cli-cobra` deviation lists it. No test checks overview completeness against packages (I searched for tests that read `overview.md`). Covered.
- **Edit rule in `internal/shellguard/rows.go`** (`editToolsRule`, `codexEditToolsRule`): the python and shell-edit steers and notices pick it up through the constants. `rows_test.go:59` checks it by the constant, so it stays green. The wording is scoped more narrowly than the other surfaces (F3).
- **Both edit-directive stencils and `internal/editdirective/doc.go`**: the two engine copies match each other. The `doc.go` line says "to another file" and drops "or within one" (F3). No test pins the directive text (searched).
- **Declared PATTERN changes**: the directive declares none. The `pattern/` edit is a background deviation list, which is allowed.
- **Commit messages and departures**: neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The messages match the diff.

**Findings**

**F1 — BLOCKING — design — `internal/shellguard/readonly.go:38`**
- **Problem:** the read-only lym row lets every `lym quarry` subcommand through, because the entry is `"quarry": nil`. The diff adds `move` under `quarry`, and `move` writes files. So a read-only session, such as a reviewer launched with `ReadOnly`, can now change any file in the worktree through `lym quarry move`.
- **What it breaks:** this contradicts the row's contract. `readonly.go:13-14` says "every lym verb but the reads ... are refused". `shellguard/doc.go:98` says "The session that sets it may only read and write its one output file". The allow-list comment at `readonly.go:25` still says the listed modules "read ... the glyph alphabet".
- **Evidence:** `readonly.go:31-40`, `shellguard/doc.go:97-99`, `claudeengine/doc.go:581-584`.
- **Fix:** give `quarry` an explicit list of its reads (`toc`, `glyphs`, `resolve`, `expand`, `probe`) so `move` is refused. `readOnlyLymRefusal` then names those reads, and a row-test case should refuse `lym quarry move` under read-only.

**F2 — LOW — consistency — `docs/overview.md:1482-1483`**
- **Problem:** the quarry entry still opens by calling the module "read-only repository queries ... (`internal/quarrycli`; `lym quarry toc|glyphs|resolve|expand`)". The added lines 1491-1494 then say `move` is no query.
- **Effect:** the module's opening sentence no longer holds for the whole module.
- **Fix:** say the module holds the read-only queries plus one write verb, `move`, and add `move` to the verb list there.

**F3 — NIT — consistency — `internal/shellguard/rows.go:82,86` and `internal/editdirective/doc.go:12`**
- **Problem:** these say to move a declaration "to another file". The stencils (`contracts/stencils/engine/{claude,codex}/edit-directive.md`) and the help say "to another file, or within one".
- **Effect:** `editdirective/doc.go` claims to restate every rule the copies carry, but this one is narrower.
- **Fix:** add "or within one" to both places.

**F4 — NIT — consistency — `internal/quarrycli/verbs_test.go:4-5`**
- **Problem:** the header now says "Every verb reaches quarry.TOC, Glyphs, Resolve or Expand, which read files and spawn no process".
- **Effect:** that no longer holds. `move` by `path:start-end` reaches none of them, and it writes files under `t.TempDir()`.
- **Fix:** say the queries read files, `move` writes only under the temp fixture, and nothing spawns, so the file stays in tier 0.

**Tool calls**

1. `git grep` for tests or docs pinning the edit-rule text, quarry in the shellguard and claudeengine tests, and quarry lines in `docs/overview.md`. My context lacked the overview's quarry entry header and any test pinning the edit rule.
2. `git grep` for linemove mentions in docs and pattern, tests reading `overview.md`, and pins of the edit-directive text. This checked whether the new package needs another listing.
3. `sed` of `internal/shellguard/doc.go:92-104` and `internal/shuttleengine/claudeengine/doc.go:575-592`, plus `git grep` for quarry in shellguard and shuttle tests. My context lacked the read-only contract text.

I created no throwaway repositories.
