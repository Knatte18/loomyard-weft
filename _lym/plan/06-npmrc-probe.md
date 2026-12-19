# Card 6 — npmrc-probe

**Create:**
- `plan:internal/tenting#NodeConfigFiles` -> `func NodeConfigFiles(home string) []string`
- `plan:internal/shuttleengine#nodeConfigRefusal` -> `func nodeConfigRefusal(readable []string, stopped string) error`

**Edit:**
- `internal/shuttleengine#checkStart`
- `internal/tenting_test#TestConfinement_CheckProbesReads`
- `internal/shuttleengine#TestCheckStart_RefusesATentThatCanReadCredentials`
- `internal/shuttleengine/doc.go`
- `pattern/PATTERN-tent-exits.md`

**Uses:**
- `internal/shuttleengine#tenterSeams.userHome`
- `internal/shuttleengine#tentCredentials.refusal`

**After:**
- `2-agent-cache-policy`

**Intent:**
Keep a registry token out of the Node toolchain read the shipped policy grants (D6): the check start refuses a start while a granted Node install holds an npm config file it can read.

- `tenting.NodeConfigFiles(home)` lists, for each install directory under `<home>/.local/share/fnm/node-versions/*/installation`, the paths `etc/npmrc` and `lib/node_modules/npm/npmrc` that `os.Lstat` finds.
  The pattern is the `fnm-node` grant's path joined with fnm's `installation` directory.
  The answer is sorted and absolute, and empty with no install.
  It goes in `internal/tenting/readprobe.go`.
- `checkStart` appends `NodeConfigFiles` of `seams.userHome()` to the paths it probes for reading, after the credential paths.
  A home that cannot be found is an error naming `HOME` as the way forward.
  It splits the readable paths the report names:
  - a credential path goes to `credentials.refusal`, as today;
  - a Node config path goes to `nodeConfigRefusal`.
  Credentials refuse first when both are readable.
- `nodeConfigRefusal` names each file and says a Node install's npm config can hold a registry token, so `stopped`.
  Its way forward: remove the file from a host shell, or turn `shuttle.tenting` off for the hub.
  It carries the `RefusalOperatorApproval` mark through `shedengine.MarkRefusal`, so the run halts for the operator, who alone can take either step.
  Bound: an `npmrc` under any Node install refuses every hub's tented starts on that machine until it is removed.
  tenter's `exec` access includes read (tenter v0.16.0 `docs/grants-file.md`), so under the shipped `fnm-node` grant every such file the user can read is readable in the tent, and the probe refuses while one exists, as D6 says.
  A file whose mode denies the user a read holds no token a tent could reach, and refuses nothing.
  Its input is a check start on a machine whose fnm install holds `etc/npmrc` readable to the user.
- `internal/shuttleengine/doc.go`'s list of the paths the check start probes gains the Node installs' npm config files and their refusal.
  `pattern/PATTERN-tent-exits.md`'s bullet on what each start's check probes names them too.

Tests, both tier1 since they run the real probe:
- `TestConfinement_CheckProbesReads` builds `<base>/.local/share/fnm/node-versions/v22.24.0/installation/etc/npmrc` and `.../lib/node_modules/npm/npmrc`, both readable.
  It asserts `NodeConfigFiles(base)` lists exactly both, in sorted order, and lists nothing for a fresh base with no install.
  It probes them no further, since the existing `openFile` assertion already pins that a readable file is reported.
  Every existing assertion stays.
- `TestCheckStart_RefusesATentThatCanReadCredentials` gains `ANodeInstallsNpmConfigRefusesTheLaunch`.
  It writes `<root>/.local/share/fnm/node-versions/v22.24.0/installation/etc/npmrc`, makes the credential directory unreadable, and sets the fixture runner's `tenter.home` to answer `root`.
  It wants a refusal naming that file and `remove the file from a host shell`, marked `shedengine.RefusalOperatorApproval`.
  The other rows set `tenter.home` to `root` too, so no row reads the real home.

**ImpactSummary:** `checkStart` probes up to two more files per Node install and adds one refusal branch; every caller of `checkStart` gets it with no signature change.
