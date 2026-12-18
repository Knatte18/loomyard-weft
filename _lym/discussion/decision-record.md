## Goal

```markdown
Bump the tenter module in go.mod to the release that carries ten:namespaces-probe-replaced-binary.
That fix makes tenter's namespaces probe independent of its binary's path, so a pane start launched or revived through Confinement.Argv (internal/claudecli/machine.go) is no longer refused while an install renames a new lym over the running one.
Decided on run tenting-approved-followup-6eea60 (option a): the fix lives in tenter, and loomyard only bumps the module.
The tenter release tag is the operator's call; ten:orch mails the version once tagged.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): No test seam: the fix is the tenter v0.11.0 bump

Decision: The fix is the tenter module bump from v0.10.0 to v0.11.0 in go.mod and go.sum alone. The red-first gate may pass on base: no loomyard code changes, and the red-first overlay cannot separate the new tenter's probe from the base. The flipped subtest AnUnlinkedOrReplacedBinaryStartsWithEveryLayer stays as the proof on the branch head.

Rationale: The probe fix lives in tenter (ten:namespaces-probe-replaced-binary, released as v0.11.0); loomyard holds no defect of its own, so no loomyard test can fail on base.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
