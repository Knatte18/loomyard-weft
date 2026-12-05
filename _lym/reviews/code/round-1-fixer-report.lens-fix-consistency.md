```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's agreement with its surroundings and look for stale twins.

**Findings**

1. **LOW**: `internal/farmserve/scheduler.go:79`, the `drainRefusal` text.
   - It still reads "since a farm server of another handshake version or slot count starts on the farm machine".
   - This is the twin of the three drain sentences the fix corrected, which now say "or of more slots".
   - A smaller count no longer drains the server, so "slot count" is stale here too.
   - Suggested wording: "another handshake version or of more slots".
   - Check any test that asserts on this string before editing it.

2. **LOW**: `internal/gateslot/template.yaml:88`, the comment on `slots:`.
   - It says "a server that already runs keeps its count until its next start; 0 keeps the farm's own count".
   - Under the new rule a running server keeps the larger of its count and the one a start names, so a larger count takes effect at once through a drain.
   - It also still says the key is "the run slots the farm's server offers", which is the premise F3 corrected in `keynames.go` and `docs/overview.md`.
   - The template is the user-facing description of the key.
   - Evidence: `internal/farmserve/handoff.go:170-184` (joins unless the handoff names more slots) and `docs/gate-farm.md:197-199`.

3. **LOW**: `internal/farmwire/pairing.go:33`, the `SlotsFlag` doc.
   - It reads "the run slots the farm server offers", which is correct for a started server.
   - It is not stale, so no change is needed.
   - `internal/gateslot/doc.go:135` ("the run slots a start of the farm's server tells it to offer") matches the new `keynames.go` wording.

Findings 1 and 2 are the only inconsistent twins. The edited lines in `farmwire/doc.go`, `serve.go`, `overview.md` and `keynames.go` agree with `farmserve/doc.go:32`, `handoff.go:3`, `messages.go:95` and `gate-farm.md:197-199`. The `summary.md` Blast radius change to `gate` passed `lym loom validate-description`.

No throwaway repository was created.

Tool calls:
1. Bash grep over `internal`, `docs` and `cmd` for slot-count and drain phrasing, to find twins my context lacked.
2. Read `internal/farmserve/scheduler.go:75-82`, to see the full `drainRefusal` text.
