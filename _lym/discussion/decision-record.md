## Goal

```markdown
## Seen (board tidy 20261205T162940Z)

`TestConfigOverRealHub/hub-wide_board_--set_commits_in_the_Bolt_checkout` (tier2, `internal/configcli`) failed in the landing gate of `farm-rootmode-uidmap-refused` (`b2c5896f0`), and the landing went through on a rerun.

## Seen (board tidy 20261205T175408Z)

`TestConfigOverRealHub/hub-wide_fabric_--set_commits_in_the_Bolt_checkout` (`internal/configcli`) failed in the landing gate of `full-knock-off` (`335cd71f2`), and passed on a second run of the same head.
The later `area-access-probes` landing changed `internal/configcli/configcli_integration_test.go`.

## Idea

Find what the hub-wide `--set` cases race with and make them hold, or say why they cannot.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Close as overtaken by bbfccc5a6

Decision: The entry is overtaken: bbfccc5a6 made the hub-wide --set asserts accept the event record alone or with digest.md (isEventRecordCommit), and no archived failure follows it. Write the stop summary saying so and change no code.

Rationale: Every archived failure is the digest.md assertion that landed work already fixed; the cause is the digest header's per-second time, not a race, so nothing is left to change.

### Added after Discussion (parent, 2026-12-05): No bug fixed: overtaken by bbfccc5a6, no code or test change

Decision: This run fixes no bug and adds no test: bbfccc5a6 already fixed the flake, so no test can fail on the merge base. The red-first gate takes this entry.

Rationale: Under the close-as-overtaken call the diff changes no code.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
