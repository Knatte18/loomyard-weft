```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F2, F5, F6; lens `fix-proposal`).

no findings

- **F1:** `originOwnBranch` reads the same two own-name fields, in the same order, as the origin-only flow did. It only drops the other-prefix scan. When no own name is on origin, the pair is removed on its checked-out branch, as with a single other-prefix branch. I built no case where this goes wrong.
- **F2:** No request constructor I saw sets both `Local` and `Remote`. Batten's `Shutdown` and `Remove` both pass an unread-origin error through `teardownRefusal` (`internal/battencli/wire.go:405`, `:1165`), so refusing at the probe changes no error handling.
- **F5:** `one-way` fits `contracts/specs/loom-final-summary-spec.md:38`, since reverting the landing commit does not restore branches already deleted on origin.
- **F6:** The moved step keeps its own fixtures and caller cwd, and runs after the hook rows without touching their hub. The search found no remaining reference to the old test name outside the directories it excluded (`_lym`, `.lym`, `.scratch`, `.git`).

I created no throwaway repositories.

Tool calls:
- One Bash search of `wire.go`, the specs and stencils, and the tree: my context lacked batten's session-end use, the definition of **Door** and any remaining use of the old test name outside Go and Markdown.
- One Bash search of `battenshed/teardown.go` and `finishRemoval`: my context lacked how batten handles errors from the session end and from the removal.
