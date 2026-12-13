```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each changed function and branch on concrete inputs.

**Per-function list**

- `parsePiecerVerdict` (`internal/dobbyengine/piecer.go:489-521`):
  - Valid YAML: returns the strict parse unchanged. Correct.
  - `why: the driver strand had died: lym loom start brought it back` (yaml.v3 gives "mapping values are not allowed"): the fallback sets verdict, verb and why to the text after each key. Correct.
  - Multi-line plain `question:` whose indented continuation holds `: `: the YAML fails, and the fallback joins the lines with a space, as strict YAML would. Correct.
  - `why:` followed by an indented `the driver: dead` (YAML type error, a map into a string): why becomes `the driver: dead`. Correct.
  - CRLF: `TrimSpace` removes `\r`. Correct.
  - Leading prose line with no colon: ignored while `current` is nil. Correct.
  - Empty file: the YAML succeeds with a zero verdict, and `readPiecerVerdict` refuses it as before. Correct, and unchanged.
  - No line opens with a key: returns the YAML error. Correct.
  - Fallback with YAML syntax on a line (quotes, `|` or `&gt;`, a trailing `# comment`): kept literally. Wrong text (finding 2).
  - Fallback with an unindented line opening `verdict:`, `verb:`, `why:` or `question:` inside free text, or a repeated key: that line overwrites the field. Wrong field possible (finding 3).
  - Fallback with a key cased or indented differently (`Why:`, `  verb:`): appended to the field above. The verdict is refused with an error that names the field, then handed on after the deadline. Not silent; folded into finding 3.
  - YAML-first path with `why: the driver died #3 times`: strict YAML parses it and silently truncates why to `the driver died` (finding 4).
- `readPiecerVerdict` (`piecer.go:459-487`): the parse error is returned with `written=true`, and the validation is unchanged. Correct.
- `spawnWaits` (`internal/battenshed/innerrun_spawnconfirm.go:44-55`):
  - nil error gives false. Correct.
  - `ErrChildDriverStarting` logs and gives true. Correct.
  - `ErrChildParked` writes the reason file and gives true. Correct.
  - Any other error, including `ChildOwnedElsewhereError`, gives false and reaches the failure and owned-elsewhere branch. Correct.
- `Call`'s spawn block (`innerrun.go:510-543`):
  - Parked refusal while respawning: no confirmation marker, `respawns++`, Yield, and the pass exits with `ExitYield` (`sheddriver/doc.go:21`). Correct.
  - Cancelled ctx: `cancelErr` returns first. Correct.
  - Success: unchanged. Correct.
- Long park past the cap (`respawnCap` = 3):
  - Passes 1–3 are refused and counted, each writing the park reason.
  - Pass 4 onwards (`p.respawns &gt;= respawnCap`, `innerrun.go:488`) spawns nothing and reaches `runningStep` (`innerrun.go:895-897`), which overwrites the reason with the generic running text (finding 1).
  - The dobby does not chase the capped run: `runNotices` skips parked runs (`runnotice.go:215`), and `knockOffRun` runs only for `driven || battenHalted` (`knockoff.go:315`, `:330-333`). Correct.
  - After the dependencies land, the dobby's resume pass resets `respawns` (`innerrun.go:439-441`), so a later real driver death gets the full budget. Correct.
- `childSpawnError`, `StartParkedKind` case (`internal/battencli/childspawnerror.go:59-60`): an envelope with `kind: parked` wraps `ErrChildParked` and `runErr`. Correct.
  - The tented start runs `refuseRestart` in-tent before `tentedStart` (`start.go:642` before `:681`), so the kind reaches batten on that route too.
- `refuseByAct`, `ReasonParked` branch (`internal/loomcli/ownercheck.go:233-236`):
  - A parked run without `--resume-parked` writes `ErrFields` with `kind: parked` and the same refusal text. Correct.
  - With `--resume-parked`, the park is set aside and nothing is refused. Correct.

**Findings**

1. **LOW, design**, `internal/battenshed/innerrun.go:896` (`runningStep`, reached past the cap at `innerrun.go:488`)
   - Once a long park has spent the respawn cap, later passes no longer spawn, so `spawnWaits` never runs. `runningStep` then overwrites the reason file with "inner shed run still running; dobby re-checks it on each probe or child status write".
   - The batten run's status then stops naming the park, which contradicts the `spawnWaits` doc claim "so the batten run's status names the park" (`innerrun_spawnconfirm.go:42`).
   - Evidence: `innerrun.go:488-493`, `innerrun.go:895-897`, `innerrun.go:776-777`, `innerrun_spawnconfirm.go:41-42`.
2. **LOW, design**, `internal/dobbyengine/piecer.go:509-517`
   - When the strict parse fails, the fallback keeps YAML syntax as literal text, so the values differ from what strict YAML would give:
     - a quoted value keeps its quotes;
     - a block-scalar indicator becomes a leading `|`;
     - a trailing comment stays in the value.
   - Concrete case: `verdict: settled  # done` makes the verdict "neither settled nor escalate", and `verb: respawn # last` names an unknown verb. Either hands the stop on at the deadline, which is the fall-through the record rules out.
3. **LOW, design**, `internal/dobbyengine/piecer.go:510-514`
   - In the fallback, any line opening with an exact key word and a colon replaces that field, and a repeated key takes the last value instead of being refused.
   - Concrete case: free text in why that wraps onto a line beginning `verb: …` replaces the recorded verb.
   - A key cased or indented differently (`Why:`) is glued onto the field above, so `verb` becomes `respawn Why: …` and the verdict is refused.
4. **LOW, design**, `internal/dobbyengine/piecer.go:497-500`
   - The YAML-first path accepts a `why` or `question` holding ` #` and silently drops everything after it, because strict YAML reads it as a comment (`why: the driver died #3 times` gives `the driver died`).
   - The text is lost without an error.
   - This behaviour predates the diff, but the new function keeps strict-first, so the slip stays.

No throwaway repositories were created.

Tool calls:
1. The yaml import, `PiecerVerdict`, the `childSpawnError` body and its caller in `wire.go`. My context lacked the yaml library version for duplicate-key and type-error behaviour, and the spawn seam that feeds `childSpawnError`.
2. `failedRun`, `tentedStart` and `childRefusalKind`. Needed to check whether the parked kind survives the tented or brokered start route.
3. The `knockoff.go` callers of the driver chase, and `reportState`. Needed to check whether a capped park is chased, and whether `runningStep` overwrites the reason file.
