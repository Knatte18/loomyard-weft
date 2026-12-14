# Relevant code

- `internal/toolfloor/toolfloor.go` `CheckGit`, `CheckTmux` — git and tmux floors the setup checks reuse
- `internal/gatecli/farmssh.go` `farmSetupPackages`, `renderFarmSetupScript` — the farm's apt install, the pattern this verb's apt route follows
- `internal/langtable/languages.yaml` — rows that gain the `machine` block; the farm block's programs and system packages
- `internal/langtable/langtable.go` — row parsing where the required `machine` block is checked
- `internal/machinecli/cli.go` — the `lym machine` group the `setup` verb joins
- `internal/machinecli/doc.go` — the group's seams and audience rules the new verb follows
- `internal/hubregistry/hubregistry.go` `Live` — lists the live hubs whose rows the verb reads
- `internal/gateslot/language.go` `Config.Language` — resolves a hub's row from `gate.scoper`
- `internal/githubclient/token.go` `resolveToken` — the token sources the token item reports
- `internal/shuttleengine/claudeengine/loginrenew.go` — how a Claude account's login is judged
- `internal/configcli/preset.go` — the language presets, which install nothing
- `internal/gocmdenv/doc.go` — the gate's `GOTOOLCHAIN=local`, why Go gets no apt route
- `internal/clihelp/annotations.go` — the operator audience labels the index and refuses no caller
- `internal/gateslot/template.yaml` — `gate.farm.toolchains` rows a tier run needs on `PATH`
- `docs/getting-started.md` — the install steps the verb joins
- `docs/research/harness-gap-survey.md` — gap 5, which this change acts on
