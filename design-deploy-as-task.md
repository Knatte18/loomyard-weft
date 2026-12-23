# A deploy is an entry of its own on the board, D1, that waits on the tasks it is to hold

`deploy-as-task` · Note · feature, landing, dobby, board, batten

## What is missing

`landing.deploy` runs a command after every landing into a branch of `landing.deploy_branches`.
There is no way to say "deploy once these tasks have landed".
Today the orch must keep that in its head: get woken by the right landings, hold back a task that must not come along,
run the deploy, and release what waited for it.

## The idea

A deploy is an entry kind of its own, `deploy`, beside task, note and project.
It runs no writer and lands no code.

- **It has its own place on the board.**
  The board draws deploys in a section of their own, `Deployments`, above the projects, and `lym board list` groups them too.
  Its handle letter is `D`, as in `D1`, reserved as `T` and `P` are, so no type label may begin with it.
  It belongs to no project, since it carries what several projects landed.
  Its row shows what it waits for, what waits for it, and once it is done the commit it deployed.
- **It waits as any task does.**
  Its `depends_on` names the tasks the deploy must hold, and the dobby starts it once they have landed.
- **It runs the repository's own deploy command** in the prime, from the commit at the tip of the parent branch.
  Which command is hub config, so every repository can use it; a hub with none refuses such an entry.
- **Other tasks can wait on it.**
  A task that needs the new version installed names the deploy in `depends_on`, instead of standing as a draft with a wait written in prose.
- **It keeps out what must not come along.**
  A task that waits on the deploy cannot start before it.
  A task already running can still land first, so while a released deploy waits, the task it is to keep out must stop before it lands.
  The deploy names such tasks.
- **It tells the orch how it went**: deployed with which commit, or failed with the command's output.
  A failed deploy is a stop, and what waits on it stays waiting.
- **Releasing it is the operator's go-ahead to deploy.**
  No agent and no autonomy level releases one by itself.

## To settle

- For lym itself the deploy replaces the binary that drives the run and restarts the hubs' listeners.
  The run must survive that and still record its outcome.
- Whether landings into the parent branch wait while the command runs, so that the installed commit is the one named.
- What becomes of `landing.deploy`: kept beside this for a repository that deploys on every landing, or replaced.

## The case that raised it

On 2026-12-23 a deploy was to wait for `rewrite-trial` and `away-for-auto-and-slack`,
come before `peer-join-and-roles` landed, and then release `rewrite-trial-rest`, a draft that needed the new version.
Each of those four was arranged by hand.
