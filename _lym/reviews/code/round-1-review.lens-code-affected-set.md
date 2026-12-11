```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. I looked for everything outside the diff's lines that describes the area grant list's location or what `_tenter/` holds, and checked whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

Change 1 is the new paragraph in `docs/area-contract.md` (lines 66–71). It says the grant list stays on each machine and never in `_tenter/`, gives the reasons, and names `lym config area` on each machine.
- `docs/area-contract.md:56-64` and `:114` place the list in the per-user config folder, written only from a host shell. They agree. Covered.
- `docs/overview.md:428`, `:1149-1151` and `:1161-1164` describe the grant list file beside the area file, which no process inside an area can write, and `lym config area --set grants...` as its writer. They agree. Covered.
- `docs/overview.md:761-769` and `:1006-1007` describe the `_tenter/` policy, which the operator approves with `lym tenter approve`, a changed policy refusing the next start. This matches the paragraph's approval-step claim and `internal/tenting/tenting.go:757-759`. Covered.
- `docs/tenter-network.md:4-5` and `:116` describe `_tenter/grants.yaml` as agent and gate-run policy. Nothing there says or implies that the area reads it. Covered.
- `internal/areaengine/doc.go:44-49` and `:138`, and `internal/areacli/doc.go:28` and `:89-92`, place the grant list file in the user's lym config directory. They agree. Covered.
- The code: `internal/areaengine/ruleset.go:62-64` grants write and exec on `geom.HubRoot`, which bears out the claim that a process inside writes the Bolt checkout. `internal/areacli/configarea.go:44` and `:112-116` show the grant-list write refuses inside every area. Both bear the paragraph out. No code reads `_tenter/` for the area. Covered.
- `docs/research/llm-code-run-unconfined.md` and `docs/research/README.md` mention `_tenter/` only for gate and step confinement, not the area grant list. The diff acts on no study, so no preamble update is due. Covered.

Change 2 is the line added at `pattern/PATTERN-config-layers.md:84`, saying no part of the grant list is read from `_tenter/`.
- `pattern/PATTERN-config-layers.md:78-86`, the rest of the local-files bullet, is consistent. Covered.
- `PATTERN.md`, the `PATTERN-config-layers` summary line, is unchanged and needs no change, since the added line refines a background bullet and not the rule. Covered.
- `pattern/PATTERN-closed-area.md:14-16` puts the grant list file beside the area file, outside the hub. It agrees. Covered.
- Declared PATTERN changes: the directive declares none, so there is nothing to check landed. Covered.

Commit `ec56a9cf` and its trailers: the message says docs only and that the list stays machine-local. It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for a docs-only change. Covered.

Stencil wording: the diff touches no stencil. Not applicable.

**Findings**

None.

**Tool calls**

1. One grep of `grant list`, `grants.yaml` and `area.grants` across `docs`, `pattern`, `PATTERN.md` and the `areaengine` and `areacli` `doc.go` files, plus a list of the research docs that mention `_tenter`. My context lacked the full set of places outside the diff that describe the grant list's location.

I created no throwaway repositories.
