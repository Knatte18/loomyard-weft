---
round: 2
focus:
  - "internal/kwinplace/doc.go, the paragraph on desktop homes: does each sentence hold against the code for a window with and without a home, under each mode including off, and for one whose placement failed or that was left where it opened? Check against updatePlaces and rehome in places.go, Settle, and their callers in flow.go."
  - "internal/kwinplace/doc.go around lines 52-53: can a window that takes its title only after KWin adds it show on another desktop before arm.js moves it, and does the comment hold either way?"
  - "internal/yamlengine: do the comments on SetSparse (layers.go), SetValues and SetResult.Unknown (set.go) match the code for an open map with and without a shape? Check which values are read as flow YAML, string or resolved scalar in setShapedValue and openMapEntryNode, and which keys unknownKeys and shapedKeyError treat as unknown or as errors."
  - "internal/yamlengine/doc.go, the package doc: does what it says each layer operation takes (openMaps, wholeEntries, the per-name maps, the keys to remove) match the signatures of every layer operation it lists?"
  - "internal/weaverengine/run.go, the finishRun docstring: for which kinds of re-entered stop does the first fixer run on the last rung? Check reentryFixer and nextFixerRung."
---

The round-1 diff changes comment lines only, so the open question in each place is whether the comment matches the code it describes.
