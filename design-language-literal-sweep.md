# Sweep the Go literals left outside the language table

`language-literal-sweep` · Task · enhancement, gate, webster, weaver, friction

Depends on: [`csharp-seeds-by-plan-kind`](design-csharp-seeds-by-plan-kind.md), [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md)

## Seen (orch, 2026-12-05)

The language table (`language-table-gate` and `language-table-farm` landed, `language-table-plan` running) moves the gate, shell guard, landing,
farm and plan checks onto table rows.
Production code outside the table and outside the per-language adapters still assumes Go by literal `go.mod` or `"go"`:

- `internal/websterengine/verifygate.go` and `internal/weaverengine/verify.go` open `go.mod` in the worktree;
- `internal/gatecli/only.go` and `internal/gatecli/tierrun.go` stat or read `go.mod`;
- `internal/failuretrace/trace.go` reads `go.mod`;
- `internal/testcover/spawnscan.go` compares a value to `"go"`.

The adapters themselves, such as `internal/dotnetimpact`, `internal/gatecli/redfirstdotnet.go` and the go scoper in `internal/impactset`, are meant to be language-specific.

## Idea

Once `language-table-plan` lands, sweep production code for language literals outside the table and its adapters,
and route each through the language table's row, or say why it is Go-only by design, such as lym's own tooling.
Extend the tier0 literal scan `language-table-plan` adds so a new one is caught.
