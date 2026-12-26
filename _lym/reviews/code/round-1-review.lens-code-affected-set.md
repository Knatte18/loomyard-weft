```yaml
lens: code-affected-set
outcome: reported
```

Task: review as the `code-affected-set` lens what the diff forces outside the lines it touches.

**List: per change, the set found**

1. **`PATTERN.md`, `PATTERN-network-module` entry gains a clause and a second link**
   - Format checker in `internal/pattern`: covered.
     - The file is 13,828 bytes, under the headroom line of 95 % of 16 KiB (`internal/pattern/check.go:16-19`).
     - The added clause is short, and by my estimate the rule text stays under 280 characters.
     - `(test)` and the `[background]` link still close the line, so `EntryRuleText`'s tail patterns match (`check.go:43`, `check.go:80`).
   - Prompts that inline the overview: covered. The link target is relative to the repository root, like the entry's `pattern/` link.
   - `pattern/PATTERN-network-module.md`: covered. It holds the module's rules, none of which changed, so it needs no edit.
   - Other mentions of the entry: my search of `.md` and `.go` files found none that quotes its text.
   - Declared PATTERN changes: my directive declares none, so there is nothing to check.
2. **New `docs/security.md`**
   - Pages it links to: covered. The files exist, and the headings behind its four anchors are present: `hub-view.md#trust-boundary`, `gate-farm.md#finding-machines-on-the-local-network`, `PATTERN-peer-join.md#the-wsl-bound` and `#linking-through-a-relay`.
   - Doc indexes: covered. `README.md:250-258` lists selected docs and also leaves out `docs/hub-view.md`, so the omission breaks no rule. The board entry asks only for the `PATTERN.md` link.
   - Other text that states lym's threat model: covered. The search found `docs/hub-view.md:40`, which the page links to, and older studies, which are not rewritten.
   - Board note `accept-open-security-risks`: covered. It lists the same eleven risks in the same order. A fix that adds, drops or moves an open risk on the page makes the note out of date too.
3. **Study preamble, `status: acted-on` and a new `outcome`**
   - Index entry in `docs/research/README.md`: covered. It is updated in the same commit, and it opens with none of the three status words, as `docs/research/README.md` and `cmd/lym/researchpreamble_test.go:203` require.
   - Preamble fields: covered. No field was added, and each of the five items names a slug, project or file, or says it is turned down.
   - Study body: covered. It is unchanged, as `pattern/PATTERN-research-preamble.md` requires.
   - Board entries the outcome names: covered. All exist, and the three recurring notes carry `recur`.
4. **Commit message**
   - Covered. It has no trailers and needs none: no departure, loosened check or bug fix. Its claims match the diff.
5. **Stencils**
   - The diff changes none.

**Findings**

None.

**Tool calls**

1. A search for references to the sibling docs, the study, the entry name and "threat model" wording. My context had only the references to `security.md` itself.
2. `internal/pattern/check.go`, `pattern/PATTERN-network-module.md` and mentions of `PATTERN.md`. The context held the size constants but not the rule-text parsing, and the background file's output had been cut off.
3. `cmd/lym/researchpreamble_test.go` by search, the opening of `docs/overview.md`, and the doc links in `README.md`. The context lacked the test's assertions and the doc index.

I created no throwaway repositories.
