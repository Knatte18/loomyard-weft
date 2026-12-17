---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, plan round 1

## Changes

- **F1.**
  Card 12 has the trim test name its hold file with `.hold`, which `internal/gaterun/prebuild.go:40` confirms is the value of `gaterun.PrebuiltHoldSuffix`.
  Card 16's table gains the `fslink.IsLink` row and names the two `fslink` creators on the `links.Create` row.
  Card 9 gives the update test a fixed `Options.Machine`, and names the language facts `farmkit.ListenerOptions` passes.
- **F2.**
  Card 10 names the `Guards` fields.
  Card 11 defines the refusal's trigger and what the stand-in does with the other fields.
  Card 15's claim says that no request turns a guard on.
- **F3.**
  Card 9 keeps `FrameProvisionState` with `hub.control`, and `ProvisionChannel` claims no frame type.
- **F4.**
  Of the two changes the review offers, the named role was taken: D6 in the decision record has the wrapper script set the helper-role variable.
  Card 11 defines the `farm` role, card 18 sets it, and the overview's `helper-role-by-command-line` decision names it.
- **F5.**
  Card 8 converts `tarballFiles`' kind and names it as a target.
  Card 12 says which constant keys it afterwards.
- **F6.**
  Card 16 writes both files at mode 0600.
- **F7.**
  Card 8 moves the layout sentences of the protocol's package doc to `lymnet/farmlang`, and edits `lymnet/farmlang/farmlang.go` for it.

## Self-check

- fix-consistency, LOW (card 11, the refusal's sentences split apart): fixed.
- fix-consistency, LOW (card 8, "no target names them" beside a named test member): fixed.
- fix-proposal, LOW (card 9, no test reaches the channel dispatch): fixed, as a case in `TestProvisionIsSentOnlyToAFarmOfThisProtocol`.
- fix-proposal, no severity, outside its lens (`Dependency`'s doc comment names farm-layer functions): fixed in card 8.
- fix-claims: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
