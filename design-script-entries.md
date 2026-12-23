# Actions: a board entry that runs a named script, such as a deploy, once the tasks it waits on have landed

`script-entries` · Task · feature, landing, dobby, board, batten · running · Discussion-Bouncer

Decision record: [Sketch](decision-script-entries.md)

## What is missing

The board can run agents' work, but not a plain script at the right moment.
The first need is a deploy that is to come once certain tasks have landed.
Today the orch must keep that in its head: get woken by the right landings, hold back a task that must not come along,
run the deploy, and release what waited for it.
`landing.deploy` does not cover it: it runs a command after every landing into a branch of `landing.deploy_branches`.

## The idea

An entry kind of its own that runs a named script, beside task, note and project.
It starts no agent and lands no code.
A deploy is one such script; a measurement, a cleanup or a build of test data are others.

- **The scripts are named in the hub's config**, each with its command and settings, such as `deploy: ./update-plugins.sh`.
  An entry names a script and never holds a command line:
  agents write the board, so a command there would let any of them run anything in the prime.
- **It waits as any task does.**
  Its `depends_on` names the tasks that must land first, and the dobby starts it once they have.
- **Other entries can wait on it**, such as a task that needs the new version installed.
- **It runs in the prime**, from the commit at the tip of the parent branch.
- **It tells the orch how it went**: done with which commit, or failed with the script's output.
  A failure is a stop, and what waits on the entry stays waiting.
- **It has its own place on the board**: a section and a handle letter of its own, belonging to no project.
  Its row shows the script, what it waits for, what waits for it, and once done the commit it ran on.
  The operator chose the name on 2026-12-23: the kind is `action`, its section `Actions`, its handle `A1`.
  `A` is reserved as `T` and `P` are, so no type label may begin with it, and lym's glossary gets the term.

Settings of a script in config, which a deploy turns on and most scripts leave off:

- **The operator releases it.**
  No agent and no autonomy level releases an entry with such a script.
- **It can hold back landings.**
  A task already running can land before the entry starts, so the entry names the tasks that must stop before they land until it is done.
- **It replaces lym.**
  For lym's own repository the deploy replaces the binary that drives the entry and restarts the hubs' listeners.
  The run must survive that and still record its outcome.

## To settle

- Whether landings into the parent branch wait while a script runs, so that the commit it runs on is the one named.
- What becomes of `landing.deploy`: kept for a repository that deploys on every landing, or replaced.

## The case that raised it

On 2026-12-23 a deploy was to wait for `rewrite-trial` and `away-for-auto-and-slack`,
come before `peer-join-and-roles` landed, and then release `rewrite-trial-rest`, a draft that needed the new version.
Each of those four was arranged by hand.
