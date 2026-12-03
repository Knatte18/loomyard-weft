# Card 25 — area-docs

**Prosa:**
- `README.md`
- `docs/overview.md`
- `internal/heddleengine/glossary.md`
- `docs/research/platform/landlock-abi9-kernel-2026-11-30.md`
- `docs/research/README.md`

**Intent:** D16's docs and claim, the glossary entry, and the study preamble the build acts on.

`README.md`, in `## Beyond the run`, states:
every agent lym starts runs with bypass permissions, and lym belongs on a machine the operator will hand to its agents;
a hub without an area is best booted from a Konsole window, not a VS Code terminal, whose AppArmor label grants agents user namespaces;
an area needs Linux 7.1 or later, for Landlock ABI 9;
for an area hub, what the area closes (acting outside the hub but over TCP, UDP and the user's pseudo-terminals, reading a secret outside it, persisting code that later runs outside it) and each non-claim D16 lists, in its words:
a kernel exploit; data leaving over the open network; any TCP or UDP service on the machine, loopback and link-local included; any pseudo-terminal of the user, host shells and other hubs' panes included; code a host program runs from a directory outside the hub that an operator's `write` row grants; any commit on `deploy_branch`, which the area's token can push, running on the host when the operator deploys it, its deploy tooling during `lym area deploy` included; which sender posted within the hub; another hub's trust in an area hub; what the relay does in Slack with this machine's bot on area-written input (the queued posts, the public channel per orch named from the board project with the operator invited, bridge channels with other machines' bots through which an area hub's orch mail reaches other machines' orchs with this machine's standing, and the orch and bridge channels of any beam an agent can make the relay rename and archive); and what pane output and clipboard writes reach the operator's terminal;
that with an area on, the operator runs lym and git over the hub only from a shell window of the hub's server, no host program runs git over an area hub (a shell prompt's git status and a file manager's or editor's git integration included), and the operator opens no area worktree in host VS Code;
that once the area is off, host lym and git read the hub state agents wrote;
and that a host rewrite of `~/.gitconfig` reaches an area only at its next `lym area stop` and `lym area start`, the area's git reading no global config until then.
The `## Names at a glance` table gains an `area` row.

`docs/overview.md`'s `## Modules` gains an **area** bullet beside creel and slack: `lym area` (`init`, `show`, `start`, `stop`, `slack-setup` and the hidden `supervise`, `exec`, `boot-session`, `attach-client`, `git-credential`), the area file and its keys, the supervisor and its verbs (`boot`, `attach-scope`, `cap-memory`, `kill-scope`, `slack-relay`), and Stage 1's Land deploy skip; the package tree gains `internal/areacli` and widens `internal/areaengine`'s line to the ruleset, supervisor and client.
The **slack** bullet, which says the relay starts through a double fork and keeps its files in the hub's `.lym/slack/`, gains that for an area hub the supervisor starts the relay through the `slack-relay` verb and its setup, maps and relay files sit in the area state directory (cards 22, 23);
the **reed** bullet's attach description gains that an area hub's attach runs its client under the area through the supervisor (card 16).

The glossary gains, after the `hub` line, D16's line verbatim:
`- **area**: a hub's closed area: one Landlock domain around its tmux server and every process under it, its supervisor outside. Never: jail, container.`
The orch-prompt's glossary passage renders from this file (`Glossary()`), so no other file changes with it.

`PATTERN-research-preamble`: the ABI 9 study's preamble `outcome` and its index entry in `docs/research/README.md` name that the closed area's Stage 1 is built on it (supervisor, ABI 9 ruleset and socket grants, attach client), with `status: acted-on` kept.
The prose cards' statements are reviewed by reading, so no test is planned for them.
