---
round: 1
focus:
  - "internal/yamlengine/set.go, scalarSetTag fallback: the parse-and-take-the-resolved-tag path was reached only from null leaves and now also takes values a bool or numeric leaf cannot decode. Settle what it does for every kind of value text now reaching it, including text that parses to no node, to a mapping or sequence, to an alias or anchor, or not at all, and what node tag and style then get written."
  - "internal/yamlengine/set.go, decodesUnderTag: settle whether decoding a hand-built scalar node under a tag agrees with how the module loaders decode the written file, across the leaf tags the templates carry and boundary values such as yes/no/on/off, quoted text, floats on int leaves and ints on float leaves."
  - "Callers of SetValues and SetSparse: a mistyped value on a bool or numeric key used to be unloadable under its explicit tag. Settle whether every write path and every loader or reader of those keys still refuses a value the key does not take, or whether one now accepts or silently misreads it. Check the change description's claim about this and its Merge danger lines against the result."
  - "The board entry asks that --set autonomy=unattended on beam lands and reads back, and it guesses at a loader typing autonomy as bool. Settle whether any decoder or reader of the key still types it as a bool, and whether the new TestDispatchSet row exercises the read-back through the consumers of the setting."
  - "Doc comments on SetValues, SetSparse and scalarSetTag, and any spec or doc describing how a set tags a value: settle whether each states the behavior the code has after the change."
---

Seed for round 1, set from the decision record, the commit messages, the change description and the diff.
