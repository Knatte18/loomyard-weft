# Card 10 — replacing-start

**Create:**
- `plan:internal/farmcore#ReplaceFacts` -> `type ReplaceFacts struct`
- `plan:internal/farmcore#Replace` -> `type Replace int`
- `plan:internal/farmcore#ReplaceListener` -> `func ReplaceListener(facts ReplaceFacts) Replace`
- `plan:internal/farmcore_test#TestReplaceListener` -> `func TestReplaceListener(t *testing.T)`
- `plan:internal/gatecli#farmReplaceListenerCmd` -> `func farmReplaceListenerCmd() *cobra.Command`
- `plan:internal/gatecli#replaceFarmListener` -> `func replaceFarmListener(location *lymcwd.Location, bound time.Duration) (farmcore.Replace, error)`
- `plan:internal/hubevents#KindReleaseRefused` -> `const KindReleaseRefused = "release-refused"`

**Edit:**
- `internal/gatecli#farmCmd`
- `internal/gatecli#runFarmListen`
- `internal/gatecli#TestFarmListenerLifeCycle`
- `internal/hubevents#importantKinds`
- `internal/hubevents/doc.go`
- `internal/reportcli/digest.go`

**Extends:**
- `internal/farmcore/doc.go`
- `internal/gatecli/doc.go`
- `docs/overview.md`

**Uses:**
- `internal/reportcli/doc.go`
- `internal/gatecli#startFarmListener`
- `internal/farmlisten#ReplaceListenerVerb`

**Intent:** Add the replacing start of a hub's farm listener, and wire the listener's binary identity and release install (D6, D7).

- `farmcore.ReplaceListener` decides from `ReplaceFacts`: farm on, a listener live, whether the live one serves the configured address, token and forward, its recorded binary digest, the installed `lym`'s digest, and its active runs.
  Farm off decides nothing to do.
  No live listener, or a live one on the installed digest that serves the configured address, token and forward, decides an ordinary start.
  A live one whose recorded digest differs, an empty one included, or that serves another address, token or forward, decides end and start when it records no active run,
  and leave when it records one, since that listener holds the hub's address and forward until it drains.
- `replaceFarmListener` refuses in a tent through `hubgeom.RefuseHubDaemonInTent`, reads the gate config, the token, the listener's state record and lock, and the SHA-256 of `selfexec.LymBinary`, and acts on the decision:
  an ordinary start through `startFarmListener`, which then starts one only when none is live;
  end and start through `runproc.EndRole` for `runproc.RoleFarmListener` and then `startFarmListener`;
  leave returns without starting, so the next gate call starts the listener on the new binary.
  Since leave covers every live listener with an active run, `startFarmListener`'s wait for a drain is never reached from here, and the verb never waits on an active run (D7).
- `farmReplaceListenerCmd` is `lym gate farm replace-listener`, its `Use` spelled through `farmlisten.ReplaceListenerVerb`, internal audience, which runs `replaceFarmListener` in the hub of the working directory and prints the decision under `listener`.
  It ends only a listener of another binary or config with no active run, so a call by hand cuts no run; `farmCmd` registers it.
- `runFarmListen` passes `BinarySHA256`, the SHA-256 of the file `os.Executable` names, read once at start (a read of the binary itself, which `PATTERN-child-processes` allows);
  `Release`, a `lymrelease.Machine` over `lymrelease.UserDirs`, `selfexec.LymBinary`, `selfexec.FarmBinary`, the home directory, `buildinfo.IsProduction()`, `farmwire.UpdateProbeBound` and `lymrelease.RunProbe`,
  left nil with a warning when a path does not resolve;
  and `RecordEvent`, which appends a `hubevents.KindReleaseRefused` event through `boardengine.RecordEvents` on the hub's board, a failed append failing nothing (`PATTERN-hub-events`).
- `KindReleaseRefused` is a release whose `lym` failed the install probe on this machine; the line's actor is the farm listener and its what names the serial and the cause.
  It joins `importantKinds`, so it reaches the operator's digest, since it explains a farm that takes no run of the hub; the comment above `importantKinds` names it.
  `internal/hubevents/doc.go`'s sentence on the important kinds, which names knock-offs, landings and run starts, names the release-refused kind too, as do the digest verb's help text and `--important` flag text in `internal/reportcli/digest.go`.

`farmcore/doc.go` names the replace decision; `gatecli/doc.go`'s farm section names the verb, what it ends and what it leaves.
`docs/overview.md`'s farm verbs gain `lym gate farm replace-listener` beside `pair`, `start` and `listen`.

`TestReplaceListener`, tier0, holds one row per decision, including a live listener on the old binary with no active run, which is ended and started on the new one,
a record with no binary digest, which counts as another binary, and a listener of another address with an active run, which is left.
It adds no measurable time to a tier0 run.
`TestFarmListenerLifeCycle`, tier1, gains a step over its real listener: `lym gate farm replace-listener` against a listener whose record names another binary digest and no active run ends it,
and the new listener's pid differs and its record carries the installed digest;
the same call against a listener with an active run leaves its pid as it was.

**ImpactSummary:** One new internal verb and one new decision; runFarmListen's new options only add the release route, one kind joins the important set, and no existing gatecli caller changes.
