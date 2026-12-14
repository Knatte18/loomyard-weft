# Card 8 — release-install

**Create:**
- `plan:internal/lymrelease#Decision` -> `type Decision int`
- `plan:internal/lymrelease#Verdict` -> `type Verdict struct`
- `plan:internal/lymrelease#Decide` -> `func Decide(machine Machine, signed Signed) (Verdict, error)`
- `plan:internal/lymrelease#Parts` -> `type Parts struct`
- `plan:internal/lymrelease#ProbeError` -> `type ProbeError struct`
- `plan:internal/lymrelease#ErrProbeInterrupted` -> `var ErrProbeInterrupted = errors.New("lymrelease: the probe was interrupted")`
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
- `internal/lymrelease#ReleaseSerial`

**Intent:** Add the install condition and the install itself to `internal/lymrelease` (D6).

- `Machine` gains `Production`, whether the receiving `lym` is production-stamped (`buildinfo.IsProduction` in production), `ProbeBound`, and `Probe func(ctx context.Context, lym string) (string, error)`, the probe the install runs; `RunProbe` with `ProbeBound` in production, a fake in `lymrelease`'s own tests.
- `Decide` returns a `Verdict`: the `Decision`, the verified manifest and the cause. In order:
  no trusted key (`Trusted` false) or a signature or platform that fails `Verify` against the trusted key decides no install, recording nothing, retried at the next offer;
  a trusted key that is the machine's own (`Trust.Own`) decides no install, since that machine is the signer;
  a serial below the one `ReleaseSerial` reads from the release directory decides no install;
  a machine that is not production-stamped decides dev, whose cause names the dev build and the way forward, a production deploy;
  a serial `ReadRefused` holds, or below it, decides refused, with the recorded cause;
  `Holds` true decides current; otherwise install.
- `Install` takes the machine-wide lock `lymdirs.ReleaseInstallLockName` in the release directory through `lock.AcquireWriteLock`,
  then runs `Decide` again over the same machine and offer, since another listener may have installed or refused a release while this one waited.
  On a refused verdict it returns a `*ProbeError` carrying the recorded cause, and on any other verdict but install it returns nil;
  in both it touches no file, so a serial below the release directory's, a refused serial or a release already held is never installed by the second listener.
  On an install verdict it first checks all three parts against the manifest, before any step and for skipped steps' parts too,
  since the signature covers the manifest's digests and not the fetched bytes:
  - it copies the `lym` part to a temporary file beside `Machine.LymBinary`, mode 0755, and hashes that copy with `FileSHA256`,
    so the bytes probed and renamed are the bytes checked;
  - it hashes the `lymfarm` part with `FileSHA256`;
  - it extracts the plugin tar through `ExtractPluginTar` into a `lymtemp` directory and compares `TreeHash` over `DiskTree` of it with the manifest's tree hash,
    whether or not the plugin is installed, since step 4 stores that tar.

  A mismatch returns a plain error, not a `*ProbeError`: it records nothing, runs no probe, writes no installed file and leaves no temporary file.
  Then it runs the steps in order,
  skipping each step whose target already hashes to the manifest's value, and step 4 when the release directory's manifest and signature bytes already equal the offered `Signed`'s.
  When the installed `lym` matches, so steps 1 and 5 are skipped, it removes the checked copy.
  The steps are:
  1. run the probe on the checked copy of `lym`; a failure or a printed commit other than the manifest's removes the file, records the serial through `RecordRefused` with the cause, and returns a `*ProbeError`, leaving the old `lym` in place;
     a probe error that wraps `ErrProbeInterrupted` removes the file, records nothing and is returned as it is;
  2. when `PluginInstalled` names the plugin, mirror the checked extraction through `MirrorFiles` into `PluginCacheDir`;
  3. rename a temporary copy of the `lymfarm` part over `Machine.FarmBinary`;
  4. write the release through `WriteRelease`;
  5. rename the probed `lym` over `Machine.LymBinary`, last.
  A step that dies part way leaves a file whose hash differs from the manifest, so `Holds` is false and the next offer installs again.
  `Parts` names the spooled files of the three parts.
- `RunProbe` starts `<lym> quarry probe` with `exec.CommandContext` under a timeout of the bound, logs the spawn and its end through `internal/logger`, waits on it, and returns the commit its envelope names (`PATTERN-child-processes`).
  It returns `ErrProbeInterrupted` when SIGTERM or SIGKILL ended the probe while its bound had not expired,
  since ending the process that runs the install also signals the probe, which says nothing about the new `lym`.
  The probe verb opts out of the root pre-run's stencil seed pass, so probing a binary changes no board file.

The package doc gains the paragraph the record asks for: an install replaces the `lym` and `lymfarm` beside `selfexec.LymBinary`, the plugin's cache version directory and the release directory,
and keeps user and hub config, stencils, heddle layers, the credential directory and all state outside the plugin's cache version directory, as a hand deploy does.

`TestDecide`, tier0, over a `Machine` in `t.TempDir()`, has rows for each decision: neither key nor pin (no install, nothing recorded), another key, another platform, own key, an older serial, a refused serial, a dev build, current, install.
`TestInstall`, tier0, with a fake probe, has rows: an install replaces `lym`, `lymfarm`, the mirrored plugin and the release so that `Holds` is true;
a second install of the same release renames nothing (the installed files keep their inode);
a failed probe leaves the old `lym`, records the refused serial and returns a `*ProbeError`;
an install that stopped after step 3 is completed by the next one: the row arranges that state by hand, the release's `lymfarm` already installed and the mirrored plugin in place while `lym` and the release directory are old,
and asserts that steps 2 and 3 are skipped (`lymfarm` keeps its inode) while steps 4 and 5 run, leaving `Holds` true;
with the release directory already holding a higher serial, `Install` of the lower one returns nil and renames nothing (the installed files keep their inode);
with the offered serial recorded refused, `Install` returns a `*ProbeError` carrying that cause and renames nothing;
a probe that returns `ErrProbeInterrupted` leaves the old `lym` and records no refused serial;
each of the three parts in turn differing from the manifest leaves the probe uncalled and every installed file's inode unchanged;
a plugin tar with an entry leaving its directory writes nothing outside it.
The two tests add about one and a half seconds to a tier0 run; neither spawns, and neither reaches `RunProbe`.

**ImpactSummary:** Adds fields to Machine, whose only users are lymrelease's own Holds and tests so far; the install is new code with no caller until card 9.
