```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the proposals carried out for F1, F2, F4, F8, F9, F10 and F11. I found one MEDIUM and two LOW. The other proposals held up.

**MEDIUM — the F1 role list misses webster's cold recovery strand.**
- Changed text: `hubWideRoles` in `internal/areacli/session.go`, which lists `MerriamStrandRole`, `BatchStrandRole`, `RoleVerifyFixer`, `RoleGateFixer` and the four orch-side roles.
- `recover-batch` starts a strand with `Role: string(RoleRecovery)` (`internal/websterengine/recoverbatch.go:364`, role `recovery`). That strand is named `&lt;sn&gt;:&lt;slug&gt;:recovery`.
- `recovery` is not in the list, so `NarrowsToPair` returns true for it. It does carry a slug, and `MatchesRole("recovery", …)` matches none of the listed roles.
- The recovery prefix, `webster-prefix-recovery` (`render.go:250`), sits beside `webster-body-implementer`, which tells the session to run `lym gate card-verify`. That makes it a cold implementer, so a red card gate would try to start the cold fixer through reed.
- Inside an area the recovery session would be narrowed and denied the tmux socket, which is the failure F1 was meant to remove. The reviewer's list was unverified here, as its own fix text said. I did not confirm that the recovery strand really takes the shared implementer body.
- Proposal: add the recovery role to the list, or grep the stencils for a role the review did not name.

**LOW — the F3 derivation fails open silently.**
- Changed text: `AreaRoot: filepath.Dir(os.TempDir())` in `sessionPlaces`. This is the fixer's own choice, not the reviewer's `AreaRootPath`.
- It holds only while TMPDIR is the area's run directory. If a provider, a config layer or a stencil overrides TMPDIR, or leaves it unset (`/tmp`), `AreaRoot` becomes `/tmp` or `/`.
- `SessionRuleset` compares by exact path, so the area-root rule then stays in the ruleset with no error, and the tmux socket directory becomes writable again.
- The same case also makes `TempDir` grant write on `/tmp`.
- Reading `TMUX_TMPDIR`, which `env.go:98` sets to `AreaRoot`, would be steadier. A check that `AreaRoot` really matched a rule would turn the failure into a loud one.

**LOW — F3 leaves one gap, and no test covers the `sessionPlaces` derivation.**
- The run directory is shared by every area process, since the launcher sets one TMPDIR for all. The new `TempDir` grant therefore still lets a narrowed session read and write other sessions' temp files. It no longer reaches the tmux socket directory.
- The tier-1 and tier-0 tests give `AreaRoot` and `TempDir` as literals, so none exercises the `os.TempDir()` derivation.

**No finding on the others:**
- F2: the absolute path pinned into the stored `ResumeCmd` is what the review asked for, and the resolve error propagates at all four call sites.
- F4: the refusal sits after the `testing.Testing()` guard, and `creelcli` already depends on `areaengine`.
- F9: nothing asserts the old "attach client" wait string. The only hits for that phrase are `attach_linux.go:113`, a different message, and an integration test's own text.
- F8, F10 and F11: no breakage found. The F11 rows now skip with `TestAreaCLI` when `/proc/self/cgroup` is missing, which is harmless because `Self` needs `/proc` anyway.

**Tool calls**
1. A grep for the old wait string, the webster recovery role and `agentname.Parse`. My context did not show these callers or the parse rules.
2. A grep of `recoverbatch.go` for the strand role. My context did not show which role the recovery strand takes.

I created no throwaway repositories.
