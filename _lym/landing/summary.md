# Let the change description draw on the earlier one it replaces

The session that writes a change description may now read the archived description it replaces, and the notes the run filed.
Its prompt said to read only the listed sources, and neither was listed.
A session that needed a fact the diff cannot show, such as how often a test had failed and why, therefore stopped to ask for permission.

Both are sources only of facts the diff cannot show.
Each fact is checked against the current diff before it is used, and the text itself is not copied.
Sizes, test results and other figures still come from the current tree and the run records.

## Design decisions

- The rule is one new fragment, `landing-fragment-earlier-facts`, which the writer's and the reviewer's prompts both include.
  The reviewer needs the same sources, since it reports a claim or a figure that has no source.
- The prompt says how to find the latest `summary-<UTC time>.md` beside the description, and Go passes no path.
  The earlier description is archived after the prompt's values are built, so its archived name is not known then.
- The run's notes are selected by their `filed_by` field, which names the run whose session added the note.

## To check by hand

No session has yet run on the new prompts.
At the next change description that replaces an earlier one, check that the writer reads the archived file without asking.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
