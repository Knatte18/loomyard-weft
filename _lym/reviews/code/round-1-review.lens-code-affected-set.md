```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each signature, message and behaviour the diff changes, I found what reads or describes it and checked whether it is left wrong.

**Per change, the set found and whether it is covered**

- **`areacli.RootCheck(canonicalCwd, exempt bool)` signature:** its one caller is `cmd/lym/main.go:191`. Covered.
- **`shortcutcli.Mount` / `mount` gained a `runs` predicate:** callers are `cmd/lym/main.go:387`, `internal/shortcutcli/shortcut.go:100`, and `shortcut_test.go:186` and `:244`. All are updated. The package doc's Dispatch section was updated too. Covered.
- **`hubServerWayForward` refusal text:** used at `guard.go:155`. The refusal test `cmd/lym/areahubrefusal_integration_test.go:73` expects the new text. No stencil, spec or doc quotes the old "shell window of the hub's server". Covered.
- **The host-shell exemption for shortcuts, and `lym s` leaving out its adopt:**
  - Covered: `README.md:99`, `docs/overview.md:1083`, `internal/shortcutcli/doc.go`, and `docs/overview.md:894`, which lists the shortcut's argvs and stays accurate.
  - `docs/getting-started.md:51` describes `lym s` with no area, which stays accurate.
  - Partly covered: `internal/areacli/doc.go:89` still lists only the area group, reed attach, help, `lym config area` and `lym beam start` as exempt from the hub refusal. The `lym s` exemption, which `cmd/lym` now decides, is not mentioned there (finding 1).
- **Ruleset: known_hosts read, Claude account directory write, agent-socket connect:**
  - Covered: `ruleset.go`'s Ruleset doc, now four rule kinds that carry resolve-unix; `CheckWrites`' doc exception; `areaengine/doc.go`; `docs/area-contract.md:28-46` and `:79-81`; `docs/overview.md:1087-1090`; `ruleset_test.go`.
  - Other users of `AccessResolveUnix` (`contract.go`, `show.go`, `session.go`, `attach.go`) state no count of the rule kinds. Nothing there goes stale.
- **`hostGeometry` / `hostGeometryOf` now create `claude-accounts`:**
  - Callers are `start.go:86`, `inside.go:111`, `show.go:134` and `measure.go:58`.
  - The function docs and `internal/areacli/doc.go:30` (the start's writes) are updated.
  - The docs of the `show` and `measure` verbs were not checked for a "writes nothing" claim. That lies outside this lens's budget, so it is not raised.
- **`areaengine.Env` sets `SSH_AUTH_SOCK`:**
  - Covered: the Env doc, `areaengine/doc.go:76`, and `env_test.go`.
  - The `secretNames` comment in `area_test.go:54-56` was adjusted. The other `SSH_AUTH_SOCK` assertions at `area_test.go:410`, `:588` and `:1308` set a host value that names no socket, so they still hold.
- **PATTERN entries:** the round declares no PATTERN changes. `pattern/PATTERN-closed-area.md` ("grants set by `areaengine`") still holds, since the new grants come from areaengine's Ruleset over the geometry. The Claude account path is named through `lymdirs.ClaudeRegistryDirName`, per `PATTERN-lym-files`. Nothing to land.
- **Commit messages:**
  - cf592f2ed says "No private key and no user Claude config directory is granted", which matches the diff (`ruleset.go`, `docs/area-contract.md:43`). Its `Root-Cause:` trailer names the missing derived grants and the dropped `SSH_AUTH_SOCK`, which the diff adds.
  - d932f6916 makes claims about the shortcut exemption that match `main.go:213-242` and `guard.go:48`.
  - Neither commit has a `Pattern-Departure:` trailer.
- **The "what the contract does not cover" section** (`docs/area-contract.md:92-96`) says the contract says nothing about programs outside the area that read what agents write *inside the hub*. Agents now also write `claude-accounts`, outside the hub, which host lym reads. `docs/area-contract.md:41-42` already states that exception, so this is not raised.

**Findings**

1. Severity LOW, class `consistency`. Location: `internal/areacli/doc.go:89`.
   - Summary: the package doc still lists only the area group, reed attach, help, `lym config area` and `lym beam start` as exempt from the hub refusal. Since this diff, a shortcut with an exempt argv (`lym s`, `lym a`) also runs over an area hub from a host shell, and the list does not say so.
   - Evidence: `internal/areacli/doc.go:89`; `cmd/lym/main.go:213-229` (`exemptOverAreaHub`).
   - Fix: add one sentence saying a shortcut is exempt when one of its argvs is, and then runs only those argvs.

Tool calls:
1. Grepped for the callers of `RootCheck`, `Mount` and `mount`, and for copies of the old way-forward text. My context held the definitions but not a repo-wide search for them.
2. Grepped docs, READMEs and package docs for `lym s`, the count of rule kinds and the credential wording, to find descriptions the diff might leave stale.
3. Grepped the other users of `AccessResolveUnix`, plus the docs' `SSH_AUTH_SOCK` and exemption lines, to find readers of the changed rule kinds and exemption list.
4. Read `docs/overview.md:1068-1084` and grepped `docs/area-contract.md` for environment claims, to see the overview text around the diff's line.
5. Grepped `docs/area-contract.md` and the `pattern/` files for variable, token and ssh claims, to check the environment claims and the PATTERN backgrounds.
6. Read `docs/area-contract.md:84-100`, to check the "does not cover" section against the new write outside the hub.

I created no throwaway repository.
