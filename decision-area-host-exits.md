## Goal

Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside.
This part builds D13 of P7's decision record, the Sketch `closed-area-on-landlock-abi9`, after the operator's stop of D14 step 3.
The area itself is the goal of P7's record: an area the operator turns on, in which every agent keeps bypass permissions and cannot act outside the hub.

## Scope

In:

- D13 whole: the supervisor's `window`, `hibernate` and `deploy` verbs, `lym area deploy` with `--since` and `--drop`,
  `lym area place-window`, `lym reed window` routed to the verb inside an area, and `lym ide` refused inside an area.
- Takes: the core part's supervisor verb protocol and attach client, and the area file loader with its `repository`, `deploy` and `deploy_branch` keys (D2).
- Exports: the window, hibernate and deploy verbs and their clients.

Out:

- Everything of Stage 1 (D1 to D12, D16, D17), built by the creel and core parts.

The part changes these packages:

- internal/areaengine
- internal/areacli
- internal/termwindow
- internal/reedcli
- internal/hibernatecli
- internal/battenshed
- internal/battencli
- internal/idecli

## Decisions

### D13 — Host exits as fixed supervisor verbs

The supervisor serves, besides D3, D6, D9 and D12, verbs that take no command line from the area:

- `window`: the name of a worktree that is a direct child of the hub root, never a deeper path, and no title:
  the supervisor opens it with `openat2`, `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH` from a descriptor on the hub root, refusing anything else,
  and builds the title from the name, keeping only letters, digits, dot, underscore and hyphen.
  It runs Konsole with `--separate` and the host's `lym reed attach`, given the hub root, the hub key and the worktree's name as arguments,
  which runs its client under the area (D6), and no shell after it.
  That attach takes the hub from those arguments, never from its cwd, and refuses a hub key that is not the root's;
  before it reads anything, it opens the worktree the same way from a descriptor on that hub root, `fchdir`s into it,
  and refuses when the descriptor's directory is not a direct child of the root.
  The verb starts the placement child as `lym area place-window` with Konsole's pid, which places the window as `lym reed place-window` does (`kwinplace.Spawn`).
  Its cwd is the area state directory: it takes no hub path, reads nothing under the hub root, places with lym's built-in desktop defaults, since the hub's desktop config is agent-written,
  and registers its own and its window watch's run-process records in the area state directory.
  `lym reed window` in `internal/termwindow/termwindow.go` routes to it inside an area; no hub config key, the post-window command included, applies to it.
- `hibernate`: `lym hibernate request` pauses every session as today and then asks the verb, which runs `systemctl hibernate` and nothing else.
- `deploy`: Batten's Land row (`internal/battenshed/land.go`) records a pending deploy of the landed commit through the verb and goes on, with a notice naming `lym area deploy`.
  The operator runs `lym area deploy` from a host shell;
  it clones `https://github.com/<repository>.git`, `<repository>` being the area file's `repository` (D8), into its own clone in the area state directory,
  and fetches the area file's `deploy_branch`.
  It refuses a commit not on the fetched branch, naming two ways forward:
  wait for the landing's push and run `lym area deploy` again, or drop the pending deploy with `lym area deploy --drop`.
  With no last deployed commit recorded in the area state directory, as after Stage 1's hand deploys (D14), it refuses,
  naming the way forward `lym area deploy --since <commit>`, the commit the operator last deployed, which it records.
  From that clone, never from hub records, it shows the operator the commits and the diff stat between the last deployed commit and the pending one,
  and asks for confirmation.
  Only then does it run the area file's `deploy` command there with the host's toolchain and the host's own Go caches, never the area's,
  and record the commit as the last deployed.
  It takes neither the URL nor the branch from the hub's `.git/config`, hub config, Bolt or any hub record,
  and refuses when `repository`, `deploy` or `deploy_branch` is missing, naming the way forward: write them into the area file from a host shell.
- `lym ide` refuses inside an area, naming the reason: VS Code on the host runs git over repositories the area writes.

Bound: a commit on `deploy_branch` is any commit the area's token could push (D11), so the on-branch check proves only that the commit reached the branch.
The only area-written code a verb runs on the host is that commit's own, its deploy tooling included,
which `lym area deploy` runs only after the operator has seen the commits and diff stat since the last deploy and confirmed (D16);
nothing deploys without the operator's command.
Any area process can hibernate the host or open an attach window; neither runs area code outside the area.
Nothing from the area reaches Konsole's or the placement child's arguments but the worktree's name, opened as a direct child of the hub root, and the title the supervisor builds from it.
Rationale: these exits are broken inside the area, and a deploy on request would run any commit an agent pushed with no operator having seen it;
taken from hub records, an agent would choose both the URL and the branch, and the range the operator is shown.

### D14 — Build order with two stops

1. Before any task: the operator boots a kernel with Landlock ABI 9 on Neve, by the study's install steps,
   and runs `docs/research/platform/landlock-resolve-unix-probe/main.go` there; the build starts only once it passes.
2. Stage 1: D8's socket move, inside test, area registry and hub directory first, landed before the boot; then D1 to D7, D9 to D12, D16 and D17.
   Inside an area in Stage 1, the Land row skips `landing.deploy` with a notice naming the hand route of step 4.
3. Stop: the operator runs the area on Neve and decides whether it works well enough to go on.
4. Stage 2: D13's verbs; until then the operator opens windows and hibernates by hand from a host shell,
   and deploys by hand from a host shell in a clone outside the hub of the repository the area file names, never from the prime.

The Sketch is split into tasks only when the operator takes P7 up.
Rationale: the probe's ABI 9 half has never run, and the registry and socket placement are what the core's grants and receivers take.

### Added after Discussion (parent, 2026-12-05): Account links an agent can replace stay inside the area

Decision: Accept trial 5's result as it stands: an agent with a write grant on an area account directory can replace its settings.json link or remove its plugins link, but reaches no link target. Under D10 the area's account directories are the area's own and their hooks and plugins load only in its sessions, so the swap stays inside the area. Build no guard against it in this task.

Rationale: Operator go-ahead (2026-12-05, 'fiks det') on the recommended ruling; the open-descriptor result is handled by area-restrict-hygiene.

## Constraints

- Neve runs 7.0.0-31 with Landlock ABI 8 (the probe's one run).
- Tests that need Landlock ABI 9 skip on a lower kernel, naming the missing ABI, as `PATTERN-test-speed` admits a skip that names a missing prerequisite.
- tmux's `detach-client -E` replaces a client with a shell command, and `-P` signals the client's parent (tmux man page, `detach-client`).
- `PATTERN-shell-guard-table`: the area adds no shellguard row.

## Auto-mode assumptions

- The landing deploy needs the operator's host-side command (D13).
- An area hub's windows are placed with lym's built-in desktop defaults, not the hub's desktop config (D13).

## Open risks

- Landlock ABI 9 has never run on either machine: the probe's ABI 9 half waits for Neve's kernel upgrade, and D14 makes its pass the first step.

## Acceptance criteria

- D3, D7, D13: with `<hub>/x/wt` holding a `.git` file and `<hub>/x` holding a `_bolt/_lym` and a reed config whose tmux names a script,
  `window` refuses the name `x/wt`, `boot` refuses `<hub>/x/wt`, and a host lym verb run in it refuses with the way forward, never running the script or any git (`tier1`).
- D13: a `window` request for a worktree whose name holds `;` or `=` opens a window whose Konsole and placement-child arguments carry neither character in the title; the verb refuses a worktree that is no direct child of the hub root (`tier3`).
- D13: with the hub's desktop config naming a script, the `window` verb's placement child places the window, never runs the script, and writes nothing under the hub root (`tier3`).
- D13: the attach the `window` verb starts, run with `<hub>/wt` replaced by a symlink into the area root after the verb's check, refuses, opens no attach outside the area and never runs the linked reed config's `tmux` (`tier1`).
- D13: the Land row's deploy inside an area records a pending deploy and runs nothing on the host; with the prime's origin rewritten to another URL and a hub record naming another branch, `lym area deploy` fetches from the area file's repository, checks against its `deploy_branch`, and refuses a commit not on it, naming the wait for the landing's push and `lym area deploy --drop`, after which no pending deploy is recorded; with no last deployed commit recorded it refuses naming `--since`; the commits and diff stat it shows come from its deploy clone, never from hub records; `lym ide` inside an area refuses with its reason (`tier1`).
- D13: `lym hibernate request` inside an area reaches `systemctl hibernate` only through the `hibernate` verb (`tier1`).
- Review: D14 — the Sketch's split into tasks follows D14's order, with D8's socket move, inside test and registry ahead of the boot.
