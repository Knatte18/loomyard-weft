# Card 8 — release-install

**Create:**
- `plan:internal/lymrelease#Decision` -> `type Decision int`
- `plan:internal/lymrelease#Verdict` -> `type Verdict struct`
- `plan:internal/lymrelease#Decide` -> `func Decide(machine Machine, signed Signed) (Verdict, error)`
- `plan:internal/lymrelease#Parts` -> `type Parts struct`
- `plan:internal/lymrelease#ProbeError` -> `type ProbeError struct`
- `plan:internal/lymrelease#Install` -> `func Install(ctx context.Context, machine Machine, signed Signed, parts Parts) error`
- `plan:internal/lymrelease#RunProbe` -> `func RunProbe(ctx context.Context, lym string, bound time.Duration) (string, error)`
- `plan:internal/lymrelease#TestDecide` -> `func TestDecide(t *testing.T)`
- `plan:internal/lymrelease#TestInstall` -> `func TestInstall(t *testing.T)`

**Edit:**
- `internal/lymrelease#Machine`

**Extends:**
- `internal/lymrelease/doc.go`

**Uses:**
- `internal/lymdirs#ReleaseInstallLockName`
- `internal/lymrelease#ProbeGroup`
- `internal/lymrelease#ProbeVerb`
- `internal/lymrelease#ProbeCommitKey`

**Intent:** Add the install condition and the install itself to `internal/lymrelease` (D6).

- `Machine` gains `Production`, whether the receiving `lym` is production-stamped (`buildinfo.IsProduction` in production), `ProbeBound`, and `Probe func(ctx context.Context, lym string) (string, error)`, the probe the install runs; `RunProbe` with `ProbeBound` in production, a fake in tests.
- `Decide` returns a `Verdict`: the `Decision`, the verified manifest and the cause. In order:
  no trusted key (`Trusted` false) or a signature or platform that fails `Verify` against the trusted key decides no install, recording nothing, retried at the next offer;
  a trusted key that is the machine's own (`Trust.Own`) decides no install, since that machine is the signer;
  a serial below the release directory's decides no install;
  a serial `ReadRefused` holds, or below it, decides refused, with the recorded cause;
  a machine that is not production-stamped decides dev, whose cause names the dev build and the way forward, a production deploy;
  `Holds` true decides current; otherwise install.
- `Install` takes the machine-wide lock `lymdirs.ReleaseInstallLockName` in the release directory through `lock.AcquireWriteLock`, verifies again, and runs the steps in order,
  skipping each step whose target already hashes to the manifest's value:
  1. copy the fetched `lym` part to a temporary file beside `Machine.LymBinary`, mode 0755, and run the probe on it; a failure or a printed commit other than the manifest's removes the file, records the serial through `RecordRefused` with the cause, and returns a `*ProbeError`, leaving the old `lym` in place;
  2. when `PluginInstalled` names the plugin, extract the plugin tar and mirror it through `MirrorFiles` into `PluginCacheDir`;
  3. rename a temporary copy of the `lymfarm` part over `Machine.FarmBinary`;
  4. write the release through `WriteRelease`;
  5. rename the probed `lym` over `Machine.LymBinary`, last.
  A step that dies part way leaves a file whose hash differs from the manifest, so `Holds` is false and the next offer installs again.
  `Parts` names the spooled files of the three parts.
- `RunProbe` starts `<lym> quarry probe` with `exec.CommandContext` under a timeout of the bound, logs the spawn and its end through `internal/logger`, waits on it, and returns the commit its envelope names (`PATTERN-child-processes`).

The package doc gains the paragraph the record asks for: an install replaces the `lym` and `lymfarm` beside `selfexec.LymBinary`, the plugin's cache version directory and the release directory,
and keeps user and hub config, stencils, heddle layers, the credential directory and all state outside the plugin's cache version directory, as a hand deploy does.

`TestDecide`, tier0, over a `Machine` in `t.TempDir()`, has rows for each decision: neither key nor pin (no install, nothing recorded), another key, another platform, own key, an older serial, a refused serial, a dev build, current, install.
`TestInstall`, tier0, with a fake probe, has rows: an install replaces `lym`, `lymfarm`, the mirrored plugin and the release so that `Holds` is true;
a second install of the same release renames nothing (the installed files keep their inode);
a failed probe leaves the old `lym`, records the refused serial and returns a `*ProbeError`;
an install that stopped after step 3 is completed by the next one: the row arranges that state by hand, the release's `lymfarm` already installed and the mirrored plugin in place while `lym` and the release directory are old,
and asserts that steps 2 and 3 are skipped (`lymfarm` keeps its inode) while steps 4 and 5 run, leaving `Holds` true.
The two tests add about one and a half seconds to a tier0 run; neither spawns, and `RunProbe` is reached only in production.

**ImpactSummary:** Adds fields to Machine, whose only users are lymrelease's own Holds and tests so far; the install is new code with no caller until card 9.
