# P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside

Rendered 2026-12-06 10:26 UTC; every age below is as of then.
Under: [Board](README.md).

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

Groups the parts of the closed area: area-creel-identity, area-seccomp-core and area-host-exits.

## Design

The stored decision record is the design: `lym board get closed-area --record`.
Each hub's area is one Landlock ABI 9 domain around its tmux server and every process under it (D1).
Its socket grants on `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` are its connect barrier (D5, D6);
a static seccomp filter keeps every area process in its scope and decides no connect (D4).
A supervisor outside the area boots it and serves the host exits as fixed verbs (D3, D9, D12, D13).
Every machine that runs an area needs Linux 7.1 or later, and no barrier is built for a lower ABI (D15).

## Aim (operator, 2026-12-05)

- lym works on a hub with an area and on a hub without one; a hub without one works as it does today.
- One per-hub switch, `area.enabled`, chooses between the two: off by default now, on by default once the area is ready.
- In time all of lym runs inside Landlock.
  The point is the filesystem: an agent reaches, for reading as well as writing, only the folders it is allowed, such as its own repository.
- The network stays open: no blocking by site or domain and no proxy, since research work needs the web and a proxy costs time.
  This matches D16, which grants no network right, so TCP and UDP stay open.
  Claude's WebSearch runs at Anthropic and is fine for every role; hooks log web searches and fetches.
- Each session gets only the folders its role needs, in a domain nested below the hub's.
- The area is pitched to people outside, so its interface is to be extremely clear:
  the set of folders a lym process may work in inside,
  and a strict, short and plainly listed set of what it can reach outside, each host exit and the network named.
- The area's access is thought through in full before anything more is built, so no chain of tasks rewrites itself.
  The research run `area-access-probes` has landed its report, `docs/research/platform/area-access-probes-2026-12.md`,
  on folders per session, the network's exit, the hooks' web log and the web per role.
  The operator's design calls on it were made on 2026-12-05 and stand in the bullets above.

## Parts

The parts follow D14's build order:

- area-creel-identity: D8, with the pieces of D3 and D6 it rests on, landed before the area's boot.
- area-seccomp-core: Stage 1, D1 to D7, D9 to D12, D16 and D17.
- area-host-exits: Stage 2, D13, after the operator's stop of D14 step 3.

## Landlock proven outside lym first (operator, 2026-12-05)

Lym is to get the closed area, but no more area code goes into lym until we know in full how Landlock behaves.
That overview comes from small standalone test binaries, each run in its own folder or repository outside every hub:
landlock-trial-binaries holds them.
Every area task not yet landed waits for its report, and a difference it shows from the decision record goes to the operator first.
The closed area is built last of all, with no other run in flight (operator, 2026-11-26).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Inside an area, three relay starts skip the creel daemon start** | [`area-relay-daemon-start`](design-area-relay-daemon-start.md) | darn · light | landing · Finalize | neve | `B [2]` | 23h<br>14h | slack, creel, orch, dobby |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Choosing area or no area is easy: one start verb, a host-shell switch and a warning** | [`area-switch-ease`](design-area-switch-ease.md) | darn · solid |  | 3 |  | 14h<br>14h | reed, config |
| T10 | **Hooks log every web search and fetch with its session and run** | [`area-web-hook-log`](design-area-web-hook-log.md) | darn · light |  | 2 |  | 17h<br>14h | shuttle, claude |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **An area states its inside folders and outside reach in one plain contract** | [`area-contract-show`](design-area-contract-show.md) | darn · light | T6 |  |  | 17h<br>21m | cwd, docs |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A hub daemon a narrowed area session starts runs in that session's narrow domain** | [`area-session-daemon-domain`](design-area-session-daemon-domain.md) |  | 13h<br>13h |  |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **Each session reads and writes only the folders its role needs** | [`area-session-folders`](design-area-session-folders.md) |  | 17h<br>14h | cwd, shuttle |
