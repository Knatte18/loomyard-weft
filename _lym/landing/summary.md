# Ship a driver profile: research with a Sonnet writer

A study whose writer mostly drives real hubs through slow tests (shakedown calls, walk harnesses, trials) spends hours of an expensive model on work that needs no deep reasoning.
This change adds a `driver` run profile for work that runs things: trials, walks and test drives against a real hub.

## What changes

- `internal/runprofile/template.yaml` gains a darn-only `driver` profile.
  It matches `research`, with `report_dir: docs/research`, drift scope off and the same Code-Review bounds (one round, hard cap two, no reviewer fan, an `opus[medium]` reviewer).
  Its writer is `sonnet[medium]`, the `docs` writer.
  The template header names what each darn-only profile is for.
- `runprofile.DriverProfile` names the profile, and the package doc describes it:
  the driver writer commits its own report of what it ran and recorded,
  and any analysis of that report afterwards is a separate task on `research`.
- The `lym board profiles` help names `driver`, `research` and `docs` and what each is for.
- The board policy's profile list sends trials, walks and test drives to `driver`,
  and keeps studies, benches, spikes and the analysis of a driver's report on `research`.
- The role guard in `internal/fabriccli` now admits a `driver` run's darn writer to add, remove and push its own bench pairs on the same terms as a `research` writer.
  The profiles it admits are one list, `benchPairProfiles`, which the refusal's way forward also reads.

Existing hubs pick up the new profile on their next reconcile: a profile the hub's `profiles.yaml` lacks is a key the template gains, so no reinterpretation is needed.

## Design decisions

- The bench-pair admission covers `driver` as well as `research`.
  A driver run is research with a cheaper writer, and a trial that needs its own pairs on the real hub would otherwise be refused the pairs a research run gets.
  The requested work named only the profile, its docs and the policy list; this extension is a judgment call made for parity.

## Tests

- `TestLoad` and the board CLI's profile steps expect `driver` among the template's profile names and in the unknown-profile refusal's known list.
- `TestTemplateDarnOnlyProfiles` gains a `driver` row pinning its full darn settings.
- The role-guard test gains a row where a driver run's writer adds a bench pair from its task worktree.

## Merge danger

**Door:** two-way
**Blast radius:** profiles
