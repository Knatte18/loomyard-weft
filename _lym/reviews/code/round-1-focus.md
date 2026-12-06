---
round: 1
focus:
  - "internal/farmlisten/uvlock.go and pymarker.go: does the uv.lock reader refuse versions other than 1, and does marker evaluation cover Linux, the hub architecture and the toolchain's CPython, with edges followed only when true?"
  - "internal/farmlisten/language.go wheel fetch and filter: is each wheel's sha256 checked against the lock before it is held, is the three-tag filter correct, and is the marker file written after its wheels?"
  - "internal/gatecli/farm.go, farmattempt.go, farmchoice.go and farmroute.go: does farmBar keep python local for a git source, an unsendable dependency, a lock version other than 1 or a missing uv.lock, naming the reason? Does an unheld, unprovisioned toolchain run locally with both versions and the way forward named, and does listenerDrainCause drain on a different anchor version?"
  - "internal/farmlisten/state.go and socket.go: are provisioned and hello-reported toolchains rewritten on each hello, and does the hubToolchain extra-files change carry the caller's uv into the distribution's bin?"
  - "internal/langtable/languages.yaml and langtable.go: does the python farm block match the Toolchain section (programs, version_pattern, uv-lock, run_settings with UV_OFFLINE, UV_PYTHON, UV_CACHE_DIR, UV_FIND_LINKS), and are uv-python and uv-lock named in their kind-name lists, all registries and the docs/languages.md kinds table?"
  - "Scope: the answer key's Wheel dependencies section asks for docs/python-hub.md and a tier1 farm test over a python hub; the Added-after-Discussion entry drops the tier1 round-trip test. Does the diff carry docs/python-hub.md and the doc updates the key lists, and add nothing beyond them?"
  - "Repository docs the diff touches (docs/, doc.go files, new comments): do they stay free of tooling names and follow the repository's own comment rules?"
---

Seeded from the decision record's Goal and the diff stat of the review range.
