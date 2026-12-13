# Bring the README and run diagram up to the current tool

The README had fallen behind the code. Its stale passages are rewritten and checked against the code and recipe files:

- **Run steps.** Implementation describes the default implementer, a fresh agent per batch, with `webster` as the opt-in.
  Cleanup describes friction notes being reflected over across runs, the plan's default review budget is corrected,
  and design decisions found in review are shown going to the orch.
- **Autonomy, triage and pull requests.** The `beam.autonomy` levels, the triage drafts and the later sweep at `full`,
  and the `beam.pull_request` values are stated as they behave now.
- **Commands and features.** `lym s` acts on the current prime or beam worktree.
  Commands for stopping a hub, restarting after a reboot and reviewing a pull request are listed.
  Test selection by change reach covers Python and TypeScript too, and the gate farm is mentioned.
- **Confinement.** The `shuttle.tenting` switch is described beside the closed area, Codex's permissions are stated,
  and the README no longer implies the area limits network access.
- **Open data, names and links.** Cancelled runs are tagged too, the records repository can live in the project's own,
  only self-driven beams have their own dobby and orch, and the Python and TypeScript hub guides are linked.

The run diagram's cleanup box and spent-budget label are updated to match.

The README stays an entry point: it names settings and commands and leaves their detail to `docs/`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
