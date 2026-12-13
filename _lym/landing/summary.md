# Remove the closed area and the lym area verb

The closed area was one confinement around a hub's tmux server and every process under it, lym included.
A supervisor outside the area answered a fixed set of requests.
The operator dropped it in favour of confining each LLM session, and the code lym runs, through `shuttle.tenting` (`internal/tenting`).
This change removes the area from the code.
`shuttle.tenting` and `lym tenter` are unchanged.

## What goes

- `internal/areacli` and `internal/areaengine`, with the `lym area` verb and its `lym area slack setup` subcommand.
- The `area` config module (`area.enabled`, `area.grants`), its template and grant list,
  and the per-machine area file with its loading and registration.
- Every branch taken only inside an area or over an area hub.
  Each now takes the path a process outside every area always took:
  - the root pre-run's area guard and its exempt-verb list;
  - the hub and told-directory guards (`lymcwd.InstallHubGuard`, `cliwire.InstallToldDirGuard`);
  - the area GitHub token and the memory capper that went through the supervisor;
  - the area hub registry in `hubregistry`, and `machinecli`'s area-hub refusal and skip;
  - creel's record-only geometry for area hubs, with `Startable` and `OtherArea`;
  - the Slack relay through the supervisor and the beneath reads of an area hub's files;
  - the host form of `lym reed attach` and the window, hibernate and deploy requests to the supervisor;
  - reed's area boot and the shell started from the area's rc file;
  - the area config directories in the Claude and Codex engines;
  - the area temp root in `lymtemp`;
  - the "session narrowed to one pair" checks in `runpusher`, `tendercli`, `loomcli` and `gatecli`.
    Only an area session was ever narrowed.
- `internal/testkit/prockit`, whose recordings only the area's tests read.
- `docs/area-contract.md`, `PATTERN-closed-area` and its background,
  and every passage in the README, `docs/`, the pattern backgrounds, the glossary and the orch exit stencil that described the area as live.

## Design decisions

- **Beneath opens move to `internal/beneath`.**
  `creelengine.DialSocket` still dials a hub's creel socket without following a link under the creel root,
  so the opens and dials that do this leave the area engine as `beneath.Open` and `beneath.Dial`.
  The other beneath helpers served only area hubs and go.
- **Leftover area run settings are dropped, not refused.**
  `configreg.PrepareRunSettings` refuses an unregistered module.
  A hub that still holds `area` run settings in a profile or entry would otherwise fail, so a `removedModules` set drops them unread.
  A leftover `area.yaml` in a hub's config directory needs nothing:
  no loader or reconcile walks an unregistered module's file.
- **The `deploy` stop action leaves the settlement table.**
  Only `lym area deploy` took it.
  `Module.WriteNotice` goes too, since only the area's switch used it.
- **Research reports stay as dated records.**
  Only the preambles and index entries of the studies the area acted on now name its removal.
  `landlock-cost-2026-12` and `area-outside-needs-survey` become `declined`.

## Merge danger

**Door:** two-way
**Blast radius:** cli
