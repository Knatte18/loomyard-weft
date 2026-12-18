# Bump tenter to the release with the path-independent namespaces probe

`tenter-bump-probe-fix` · Note · bug, shuttle

Depends on: [`tenter-release-probe-fix`](design-tenter-release-probe-fix.md)

Bump the tenter module in go.mod to the release that carries ten:namespaces-probe-replaced-binary.
That fix makes tenter's namespaces probe independent of its binary's path, so a pane start launched or revived through Confinement.Argv (internal/claudecli/machine.go) is no longer refused while an install renames a new lym over the running one.
Decided on run tenting-approved-followup-6eea60 (option a): the fix lives in tenter, and loomyard only bumps the module.
The tenter release tag is the operator's call; ten:orch mails the version once tagged.