# Refuse a run session interpreters of other languages

An autonomous session in a Go repository could write a Python script and run it over the gate's run records.
Both the script and the read went around the verb that reports those records.
This change adds a shell-guard row, `foreign-script`, that refuses a non-interactive session the script interpreters of every language other than its repository's.
The run-limits stencil now states the same limit and who acts in the run's place.

## What changes

- **Language table.** Each row's `files` group gains `script_interpreters`: `python` and `python3` for the python row, `node` and `nodejs` for typescript, none for go, dotnet, rust and none.
  The parser refuses a name that is not a lowercase letter followed by lowercase letters, digits and dashes,
  since the shell guard puts each name into a regular expression and into its deny text.
- **Shell guard.** `shellguard.Rows` takes the hub's language row as a fourth argument.
  A named row adds the `foreign-script` row before the read-only rows. The row refuses, in command position:
  - the interpreters of every other row;
  - `perl`, `ruby` and `php`, which belong to no row and are refused in every hub.
  A version suffix such as `python3.12` matches too.
  The zero row adds no row, so a launch outside a hub is unchanged.
  The steer names the way forward: lym's verbs, jq, grep or awk, or a helper in the repository's language.
  It also tells the session to name a figure no verb reports in its run report.
- **Switch.** The row hangs on the new `SwitchDenyForeignScripts`.
  Both engines install it and announce it for every non-interactive launch, so the orch and operator sessions keep every interpreter.
- **Gate config read.** `gateslot.LoadRefuseRaw` becomes `gateslot.LoadLaunchGuards`, in its own file.
  It returns the refuse list and the row `gate.scoper` names.
  When the full load fails, it reads both from the merged stack, as the refuse list was read before.
  The Claude engine stores the row in `shuttleengine.Config.Language`, and the Codex engine in its guard inputs and launch facts.
- **Stencil.** `loom-fragment-run-limits.md` gains a limit:
  a run analyses with lym's verbs or a helper in its repository's language.
  It never reads lym's record files in place of the verb that reports them.
  A figure no verb reports goes into the run's report, and the orch files it as a note.

## Design decisions

- In a Go hub the new row refuses `python3` even when `shuttle.deny_python` is false.
  That setting is the hub default, and the reported case ran under it.
  So the python row's advice that the operator can turn that switch off now reaches only interactive sessions and Python hubs.
  A run session whose work needs Python in another hub has to say so instead.
- `perl`, `ruby` and `php` sit in a fixed list in `internal/shellguard`, next to the language-neutral source extensions.
  No language row owns them, and no hub's row removes a refusal the list holds.
- The guard reads the hub's row once, at launch, the same way it reads the refuse list.
  A session keeps the row it started with.
- Interpreters behind a launcher (`uv run`, `npx`), `eval`, `env` with an assignment, or a shebang still pass.
  The row only reads the shell command's static text.

## Tests

The proof sits in rows of the existing `TestRows_PatternsDenyAndAllow` table. It checks:
- a Python script over gate run records is denied in a Go hub;
- `node`, `perl` and `ruby` are denied;
- `go run`, an interpreter named only as an argument, and a longer command word are allowed;
- in a Python hub `python3` is allowed, but `node` and `perl` are still denied;
- the zero language row renders no `foreign-script` row.

The existing text checks now render the row too.
The language-table parser test gains a refusal row.
The two engine tests that seed a gate config now expect the new row, which comes from the template's go scoper.

## Merge danger

**Door:** two-way
**Blast radius:** sessions
