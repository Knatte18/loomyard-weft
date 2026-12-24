# Add an action entry kind that names a configured script

A board can now hold an `action`: an entry that names one script of the hub's config and waits on other entries through `depends_on`.
It is for work such as a deploy, which must follow certain landings but has no run and lands no code.
This change adds the entry, its rules, its release and its views.
Nothing starts a script yet: a released action waits, and what depends on it waits until it is `done`.

## What changes

- A new hub-wide config module, `action`, maps each script name to a `command`, a `timeout_min` and an `operator_release` flag.
  An unknown key under a script is refused, so a misspelt `operator_release` never reads as absent.
  Every agent session is refused a write of the module, and the autonomy table has a `set-action-script` row that says so.
- An action carries a slug, title, brief, body, `script`, `depends_on`, `parked` and a status, and any other entry field on it is refused.
  Its handles take the letter `A`, so a hub's own type label can no longer begin with an `a`.
- Only the operator and an orch create, change or remove an action, and no entry changes kind to or from `action`.
- A write that sets `script` to an unconfigured name is refused with the configured names.
  An action whose script has since left the config still takes every other write.
- The README, the hub view and the static board page list actions in an `Actions` section outside every project,
  with the script, what the action waits for, what waits for it and its status.
  The hub view also releases, holds back and removes one.
- The listing shows the layer `Action` and the script's name.
- The glossaries, the entry-types spec, the overview and the hub view doc say what an action is and when to set `operator_release`.

## Design decisions

- **Status.** A write by hand can only release a draft or failed action, or make a released one a draft again.
  `running`, `failed` and `done` are left to the later code that runs the script, so no write can set them today.
- **Locks.** A running action refuses a status write, removal, rename and a change of `script` or `depends_on`.
  A done one refuses a change of those two fields.
  The locks on `script`, `depends_on` and removal also hold when a local board commit is replayed onto origin;
  the other action rules run on direct writes only.
- **The operator's release.** An action whose script has `operator_release` is released by the operator alone.
  That release stamps the script's name on the entry as `operator_release`, and any other session's release clears the stamp.
  When another session changes the script or the waits of a stamped action, the stamp goes and the action is a draft again.
  The board's own rewrites of `depends_on`, such as a prune, a rename or a raddle filing's move of a wait, keep the stamp.
- **Waits.** An action runs in the prime, so a new wait on an entry inside an open beam is refused, naming the outermost beam to wait on instead.
  The cycle check counts every action not done as waiting on each open front task of the prime, drafts included.
- **Parking an action** takes a reason alone, since an action stands under no project.

## To check by hand

- No test has been run on this change; the packages it touches were built and vetted.
- No test covers the static board page's script, so open `board.html` with an action on the board
  and check the Actions block, its search and its kind filter.
- The hub view offers `Remove` in an action's menu with no confirmation.
- A hub whose `board.yaml` has a type label beginning with `a` fails to load its board config until the label is renamed.
- An older binary reads neither the kind `action` nor its handle letter, so update every machine of a hub before the first action is filed.

New test function: `TestLoadConfig_ReadsScriptsAndRefusesInvalidOnes` in the new `internal/actionconfig/config_test.go`.
Its package is new, so its test budget was raised; `testmain_test.go` there holds the package's `TestMain`.
The rows on the entry itself are in the new `internal/boardengine/action_test.go`, which the existing `TestUpsertVerbs` runs.

## Merge danger

**Door:** one-way
**Blast radius:** board
