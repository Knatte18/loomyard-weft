```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens — attack each bound, guarantee and existing-code claim in the decision record.

**Claims attacked**
- D1 "widens no guard": broken (see F1).
- D1 "absent language reads as go" and "csharp names the dotnet row": held (`internal/planparser/reviewclass.go:64-67`, `glyphref.go:57-59`).
- D1 refusal set (unknown key, duplicate, undeclared kind, dangling farm ref, glyph collision): held for the shipped rows.
- D2/D5 "rows yield the old scoper values, narrowing source included": broken (F2).
- D3 "a `none`/`whole`-only row needs no Go change": held for gate, farm route and plan as long as the row stays data.
- D3 "no decision site reads a package-level table": broken (F5).
- D3/D5 formatter's row: broken (F3).
- D5 "union of every row" reproduces the shell guard and fixcap: broken (F1).
- D5 "every plan result stays what it is today for dotnet and python": broken (F4).
- D6 bound "reads literals only": understated (F6).
- D7 "the hub sends its own lymfarm before a run": held (`internal/farmlisten/update.go:40-47`).
- D7 bound against a stale hub-side listener: held, because the listener drains when the lym binary is replaced (`internal/gatecli/farm.go:252-253`).
- D7 "an older lymfarm refuses with today's provisioning error": held (`internal/farmserve/dependencies.go:33-35`, `provision.go:73`).
- D8 and the quarry constraint (extension map internal, Parse refuses other names): held (quarry v0.4.0 `internal/engine/extension.go:16-18`, `glyph/parse.go:15-16`).

**Findings**

F1 — BLOCKING, design, `_lym/discussion/decision-record.md` D2/D5 (Files group, union reading)
- The claim: one list of build-config names and extensions per row, unioned, gives the shell guard and the landing fixcap today's results. It cannot, because the two sites hold different sets today:
  - The guard refuses `.mod` and `.sum` by extension and has no `.work` (`internal/shellguard/rows.go:311`).
  - Fixcap names `go.mod`, `go.sum` and `go.work` by base name, plus `.csproj`, `.sln`, `.props` and `.targets` (`internal/landingshed/fixcap.go:23-26`).
  - The dotnet scope's project extensions also include `.fsproj` and `.vbproj` (`internal/gatecli/dotnetscope.go:139`).
- Counterexample: the go row lists `go.mod`, `go.sum` and `go.work`. If the guard takes extensions only, `mod|sum` drop out and a redirect into `go.mod` passes the guard. That widens a guard, against D1's own bound. If the guard takes base names too, it gains `go.work`. Either way the dotnet row holding `.fsproj` adds it to both sites.
- Fix: D2 and D5 say which row list feeds each site, or keep per-site lists that reproduce today's sets, and D5 states that bound.

F2 — MEDIUM, design, `_lym/discussion/decision-record.md` D2 Gate group / D5 criterion "narrowing source"
- Today only the go row carries a narrowing source; dotnet, none and python carry nil, so `NarrowingTrusted` is false for them (`internal/gateslot/scoper.go:106-116`, `:158-162`).
- D2 gives every row source extensions and fixture directories in Files, and no Gate field says whether narrowing is trusted.
- Counterexample: a dotnet hub's landing over a change of `.cs` files only. If narrowing is derived from Files, Finalize trusts the narrowed gate (`internal/landingshed/finalize.go:1319`), where today it does not.
- Fix: the Gate group names whether the row's narrowing is trusted.

F3 — MEDIUM, consistency, `_lym/discussion/decision-record.md` D5 vs D3 (formatter)
- D5 has the formatter read "the plan's row, through its front matter". D3 refuses by the row that holds the file's extension.
- `lym loom fmt` takes file paths and no plan (`internal/loomcli/fmtverb.go:96-123`), and it runs in phases with no plan.
- Counterexample: under D5's reading, a worktree whose plan says `language: csharp` gets `lym loom fmt x.go` refused, because the csharp row's formatter kind is `none`.
- Fix: D5 moves the formatter to a by-extension reading.

F4 — LOW, consistency, `_lym/discussion/decision-record.md` D5 "every … plan … result stays what it is today"
- Today `checkLanguageRecognized` accepts only `""`, `go`, `csharp` and `none` (`internal/planparser/validate.go:136-142`).
- Under D1, `language: dotnet` and `language: python` resolve to rows and are accepted. For python that means glyph checks off, where today the plan is refused.
- Fix: D5 states that exception, or D1 says which rows a plan may name.

F5 — LOW, consistency, `_lym/discussion/decision-record.md` D3 last paragraph vs D7 and D5
- D3 says each consumer gets the table as a value from its config load, and no decision site reads a package-level table.
- D7's farm server runs "the rows of its own embedded table" and loads no hub config.
- The shell guard's source pattern is a constant rendered into launch hooks, not a config-load consumer (`internal/shellguard/rows.go:311`, `:371`, `:403`).
- Fix: D3 scopes the rule to hub-config consumers and names the farm server and the guard as readers of the embedded table.

F6 — LOW, design, `_lym/discussion/decision-record.md` D6 Bound
- The scan matches a literal equal to an extension or name. A literal that only contains one passes: `"_test.go"`, `"*.cs"`, or a regex alternation like `\.(go|…|py)` (`internal/shellguard/rows.go:311`).
- So a new language can be re-added as an alternation in a pattern string and the scan never sees it. The bound names only literals built at run time.
- Fix: the bound names embedded literals too, or the scan matches the extension as a suffix or token inside a literal.

**Tool calls**
- Grep of `checkLanguageRecognized`, the shellguard imports and the farm listener's restart and build-id paths: my context lacked the plan-language refusal set and the listener's behaviour on a binary change.
- Read of `internal/gatecli/farm.go:240-275` and `internal/farmlisten/socket.go:198-216`: to confirm the listener drains on binary replacement (D7 stale-listener attack).

No throwaway repositories created.
