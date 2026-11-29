---
round: 5
focus:
  - "D11's read-only remount pass in decision-record.md, which D9's start probe also runs: inside the runner's namespaces, does every /proc/mounts entry it selects remount successfully, including entries hidden under the fresh /proc (on Neve, `unshare -Urnpm --fork --mount-proc` still lists mounts at /proc/sys/fs/binfmt_misc) or under a later mount over a parent directory? Is the list of exempt filesystem types stated whole, and does the D11 tier1 criterion cover a host whose old /proc holds a submount?"
  - "D11's Bound and its core-dump mechanism (RLIMIT_CORE 1): can a process of a run change the limit through setrlimit or prlimit64, including to 0, which core(5) does not treat like 1 for a piped dump? Is the Bound's claim about core dumps true of the stated mechanism, and does an acceptance criterion check it?"
  - "The declared PATTERN-gate-farm text in decision-record.md against every value the Decisions send to the farm, among them package names (D8), the caller's revision, modified flag and timeout (D12), and slot priority and expected run time (D14): does the declared text permit all of them, and does it still permit nothing the record means to keep local?"
  - "The stand-in plan in decision-record.md (Constraints, Auto-mode assumptions, the Stand-ins and D10 acceptance criteria): can each contract test pass on every host it runs on, including a farm run and a Septim set up as D19 says; does each recording, the root apt-get update, install and held-lock answers and the drvfs, 9p and wsl.conf ones included, name who records it, with which command, into which path and when; can a recorded mount table serve a RAM root whose directory the test chooses; and is anything the operator must supply listed under Open risks?"
---

Each entry covers a part of the record where this round left a BLOCKING problem open.
