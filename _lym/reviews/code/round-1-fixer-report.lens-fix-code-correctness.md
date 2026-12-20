```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`fix-code-correctness` lens).

**1. MEDIUM: the stage now refuses inside an agent's tent, where it worked before.**
- **Changed text:** `internal/restorebytes/stage.go`, `readRules`, which replaces the single `/` rule.
- **Cause:** `credentialPaths` always returns the credential directory, so `/` always gets `Except`. Tenter's `resolveChildGrants` then has to open and list `/` and every other directory above a withheld path (`os.OpenRoot(dir + "/")`).
- **Inside a tent:** `internal/tenting/agentpolicy/grants.yaml` grants `/usr`, `/bin`, `/lib`, `/etc`, `/proc` and device files, but no `/`. Listing `/` is therefore denied, and `RunStage` should fail with "tenter cannot list". The old `/` rule only needed an `O_PATH` open.
- **What it breaks:**
  - The review's focus verdict says that running from inside a tent is not a defect.
  - `TestRestoreBytes_MeasuresAConfinedRestore` should fail in any tented run that does not skip it.
  - The way forward, "make the directories above each of them readable", cannot be done from inside a tent.
- **Not run:** I read this from the code and did not execute it in a tent.
- **Possible fixes:** skip withholding when `tenting.Inside()`, since the outer tent already denies those paths; or refuse inside a tent with text that says so.

**2. LOW: no test fails if the verb stops passing the credential paths to the stage.**
- **Changed text:** `internal/machinecli/restorebytes.go`, `credentialPaths` and the `Stage` closure in `restoreRequest`.
- **Evidence:** the two new rows pass `--unreadable` to the stage by hand. With `unreadable` replaced by `nil` in the closure, every row still passes, so F2's defect (the restore reads lym's credentials) would be back unnoticed.
- **Possible fix:** an assertion that the argument list from `restoreRequest(...).Stage(...)` carries `--unreadable <credential directory>`.

I found no other wrong result or broken caller in the changed branches:
- `RunStage` and `Request` each have the one caller, and it was updated.
- Dropping `Dir: true` from the `/dev/null` rule is safe, because `addRule` masks the directory-only rights for it.

Tool calls:
- Read `restrict_linux.go` lines 108-260 in tenter, because my context did not show how a non-directory rule is applied.
