# Read a list in the relay answerer's verdict as one string

The run relay's answerer writes a YAML verdict whose keys all take one string.
An answerer agent wrote a list for one of them, so `yaml.Unmarshal` refused the whole verdict with `cannot unmarshal !!seq into string`.
Its question then went on with no reason but the parse error.

The verdict reader in `internal/relayengine/answerer.go` now reads a list of scalars given for any key as one string, its items joined by `; `.
A list holding anything but scalars still fails to read, as before.
The answerer's prompt, `contracts/stencils/autonomy/autonomy-answerer.md`, now says each value is one string and never a list, so the agent writes the expected shape in the first place.

## Design decisions

- The fix does both things: it accepts the list and tells the agent not to write one.
  The prompt line makes a list rare.
  The tolerant reader keeps a list that still slips through from sending an answerable question on unanswered.
- The join happens on the YAML node before decoding, in `answererVerdict.UnmarshalYAML`, so the verdict's fields stay plain strings and their readers are unchanged.
- `; ` is the separator because `rests_on` is read inside a sentence ("It rests on: …"), where a newline would break the recorded rationale.

## Merge danger

**Door:** two-way
**Blast radius:** relayengine
