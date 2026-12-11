---
verdict: APPROVED
---

The review range `cd0e192ab2c1e7adb9d1565980762cfa2a64fa1a..HEAD` holds one commit, `ec56a9cf`.
It changes two docs and no code.
None of the three lens forks (code-correctness, code-affected-set, code-scope) found anything, and the handler's holistic review found nothing either.

## Focus entries, each settled

- **Scope against the answer key.**
  The board entry is titled "Decide whether the closed area reads its hub-wide grants from Bolt", and its Goal leaves that question open.
  The diff answers no.
  A no needs no `areaengine` change, since `LoadGrants` in `internal/areaengine/grantsfile.go` already reads only the per-user grant list file.
  So the docs-only diff settles the Goal.
  Whether the record's empty `## Decisions` section should also hold the call is a matter for the answer key, which the rubric's `Do not flag` list keeps out of this review.
  No PATTERN entry forbids the answer, so no `Pattern-Departure:` trailer is due.
  Not a defect.
- **docs/area-contract.md claims.** Each one checks out against the code:
  - A process inside the area writes the whole hub: `Ruleset` grants write and exec on `geom.HubRoot` (`internal/areaengine/ruleset.go:62-64`), and the Bolt checkout lies under the hub root.
  - A changed agents' policy waits for approval: `internal/tenting/tenting.go:757-759` and `internal/shuttleengine/doc.go:65-67` say that a policy a pull changed stops the next start until `lym tenter approve`.
  - The area has no such step: `LoadGrants` and `ParseGrants` check only that the file can be read and parsed.
  - `lym config area` is the host-shell writer: `internal/areacli/configarea.go:112-116,215` writes the per-user file through `WriteGrantsFile` and refuses inside an area.
  
  Since the file is per machine, running the command on each machine gives the same grants.
- **Agreement with the other descriptions of `_tenter/`.**
  The new line in `pattern/PATTERN-config-layers.md` agrees with the area-contract paragraph and with the rest of that local-files bullet.
  `docs/overview.md` (the shuttle tenting passage and the dobby policy watch) and `docs/tenter-network.md` describe `_tenter/` as the policy for agents and gate runs only.
  None of them says or implies that the area's config moves into `_tenter/`.
- **Wording.**
  Both passages use the repository's own terms: hub key, Bolt checkout, agents' policy and `lym config area`.
  Neither hedges.
  Neither names F8, the earlier run or any other tooling record.
  "Either" in the area-contract paragraph refers to the two writers named in the line before it: a process inside the area, and a pull.
- **Commit message.**
  The message describes a docs-only change and says the list stays machine-local.
  It does not say outright that this closes the Goal's open question.
  The change description does (`_lym/landing/summary.md`: "This change settles it as no"), and no rubric rule requires the commit message to say it.
  Not a defect.

## Change description

Every claim in `_lym/landing/summary.md` matches the diff and the code above.
`Door: two-way` with `Blast radius: docs` fits a change that touches two docs and no record format, setting, data or outward push.
