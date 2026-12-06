```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the F1 and F5 searches and found one stale sibling.

**F1 and F5 coverage**

- **F1:** the exempt form is `lym config area` with `area` as the first argument. `ConfigAreaFromHost` is called from the one `RunE` in `internal/configcli/configcli.go:827`. The other `config` subcommands, `config reconcile` and `config menu`, have a different command path, so the `{path: "config", firstArg: "area"}` exemption never matches them and they stay refused over an area hub. The set of host-shell write routes the review named is covered.
- **F5:** every user of `BeamStartOutput` moved to the per-run name or the answer's `Output` path. Those are the definition in `file.go:213`, the `supervisor.go:221` caller, the `beamstart.go` relay, the `area_test.go:1426` glob and the `areaengine/doc.go:128` text. No caller still uses the old two-argument form. The `machinecli` `parseBeamStartOutput` matches are an unrelated function.

**Finding**

- **LOW** — `docs/overview.md:1072`: "`lym config area` shows and sets the switch like any hub key". This now holds only inside the area or over a hub with no area hub. From a host shell over an area hub, `ConfigAreaFromHost` takes a single `--set enabled=true|false` and refuses `--print`, `--resolved`, `--unset`, `--layer` and the editor. It also writes the file uncommitted and runs no git, where the sentence implies the usual commit. Neither commit touched this file. The sentence leaves a sibling stale in a way a reader would notice.

**Findings left unchecked:** none.

**Tool calls:** one Bash call. It ran the `BeamStartOutput` and `beam-start-` search and the `ConfigAreaFromHost` and `config area` search together, because my context lacked a full-repo search for other callers and docs. I created no throwaway repositories.
