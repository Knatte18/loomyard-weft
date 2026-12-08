```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F10 fix covers every place that still claims the area's restriction closes inherited descriptors.

Unchecked findings: none. F9 is decision-class with no fixer change, and F10 was checked.

No findings.

F10's premise covers every doc or code site that says the area's restriction still closes inherited descriptors (`area-restrict-hygiene`, `closeInheritedDescriptors`). I reran that search across the repository's `.md` and `.go` files, leaving out `_lym` and `.lym`. Only two files match: `docs/research/README.md:320` and `docs/research/platform/landlock-trials-2026-12.md:11-12`. Both now use the past tense and say the restriction was removed. A broader search for other wording turned up no other site in `docs`, `internal/areaengine` or `internal/areacli`, for example "inherited descriptor", "descriptors it inherit" or "closes … descriptors".

I created no throwaway repositories.

Tool calls:
- A grep for `area-restrict-hygiene`, `closes every descriptor`, `inherited above standard error` and `closeInheritedDescriptors` across the repository's `.md` and `.go` files. My context held only the two named files, not the whole repository.
- A grep of docs and the area packages for other phrasings of descriptor closing. The review's own grep covered only `internal/areaengine` and `internal/areacli` with the exact names.
