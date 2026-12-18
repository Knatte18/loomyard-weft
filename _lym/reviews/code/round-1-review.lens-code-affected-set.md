```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, I listed what reads or describes it and noted what the diff leaves wrong.

**Per change: the affected set and whether it is covered**

- **`raddleparser.BoardContext.ForeignDependency` and the new branch in `checker.dependencies`**
  - The one caller that wires it, `loomcli/raddlecontext.go:96`, is covered.
  - The doc comments in `check.go:141-143` and `doc.go:22` are covered.
  - The test fixture `fixture_test.go` (`validBoard`, `foreignEntry`) and the rows in `check_test.go` are covered.
  - The finding message is new text and nothing asserts it.
  - The other checks that read `DependsOn` (`reachable`, cycle detection, `RecheckBoard` `Dropped`) need no change to their wording or docs. Whether they behave correctly on a foreign value is the correctness lens's call.
- **`hubboard.CheckForeignDependency`**
  - One caller, wired as above. Its doc comment is covered.
  - Spec `raddle-proposal-spec.md:112` covers it only partly. The spec says a `<hub shortname>:<slug>` fails when the hub is unlisted or the hub's board holds no entry of the slug. The code also refuses a malformed value and a board that does not read (`foreignhub.go:34-39`). Finding 1.
- **`setForeignHubSeams` exported as `SetForeignHubSeams`**
  - Callers are `layoutseams.go:24` and `raddlewiring.go:111`. A grep finds no remaining reference to the old name, and the doc comment opening is updated. Covered.
- **`openHubBoard` now carries the other-hub seams**
  - Its callers in `raddlewiring.go` (`raddleRunFiling`, `Entry`, `AlreadyFiled`, `File`, `ReleaseParts`, `Parked`, `EndEntry`, `ClaimStatus`) and in `decision.go:1610,1738` read or write the board.
  - The write checks in `board.go:289-292` (`checkForeignWaits`, `seedForeignWaits`) act only on a foreign wait a write adds, so no other caller's behaviour changes. Its doc comment is updated. Covered.
- **`fileRaddleEntry` keeps a foreign dependency**
  - The doc comments at `raddlefile.go:53-54,183-184` are covered.
  - The package doc for FileRaddle (`boardengine/doc.go:585-597`) does not say which waits are dropped, so it is not stale. Covered.
  - The test row in `raddlefile_test.go` is covered.
  - `checkRaddleWaits` (`sketch.go:140`) judges only the raddle task itself, never the filed parts. Not affected.
- **Spec `depends_on` key text**
  - The agent stencil `raddle-template-agent.md:136` sends the agent to this spec for the format, so the agent can find the new form there. Its line "Give no part an edge to a task that is done" matches the local rule. Nothing in it tells the agent to drop an edge to a done entry on another hub, but that is not stale text.
- **Commit message and trailers**
  - The `Root-Cause:` trailer names both defects the diff removes. There is no `Pattern-Departure:` or `Loosened-Check:` trailer.
  - The round declares no PATTERN changes, so nothing has to land in `PATTERN.md`.
- **Repository rules (PATTERN)**
  - `PATTERN-code-conventions` is followed only partly: finding 2.

**Findings**

1. **LOW, consistency**, `contracts/specs/raddle-proposal-spec.md:112`
   - The `depends-unknown` line names only two ways a `<hub shortname>:<slug>` fails: an unlisted hub and a missing slug.
   - The code also fails a malformed value (empty hub or slug, or a slug the entry-slug rules refuse) and a hub whose board does not read.
   - Evidence: `internal/hubboard/foreignhub.go:34-39`.
2. **LOW, consistency**, `internal/raddleparser/check.go:509`
   - The `depends-unknown` message for a foreign wait spells out the form `<hub shortname>:<slug>` as a literal, separator included.
   - The separator already has one named constant, `boardengine.ForeignRefSeparator` (`foreign.go:22`), and `CheckForeignDependency` (`foreignhub.go:35`) builds its error message from it.
   - If the separator changes, this text goes stale silently, which `PATTERN-code-conventions` forbids ("a name or path that can go stale is one named constant").
   - Evidence: check.go diff line 61 in piece 005.

**Tool calls**

1. Grepped `internal` and `contracts` for wording about dropped dependencies, the old `setForeignHubSeams` name, and the raddle stencils' mentions of `depends_on` or the spec. My context held only parts of the stencil and none of the package docs.
2. Grepped the package docs of `boardengine`, `hubboard`, `loomcli` and `loomshed` for foreign-wait and raddle-filing wording, and the `loomcli` tests for `openHubBoard`. None of these docs were in my context.
3. Read `boardengine/doc.go:545-600` (the raddle filing doc) and `checkRaddleWaits` in `sketch.go`. I needed them to judge whether the filing docs and the raddle-task wait rule had gone stale.

I created no throwaway repositories.
