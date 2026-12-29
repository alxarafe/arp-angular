# Contributing

ARP Angular is at the initial design stage. Read [AGENTS.md](AGENTS.md) and the [architecture boundaries](docs/architecture/README.md) before proposing changes.

## Workflow

- Start from an up-to-date `main` and use a dedicated branch for each coherent change.
- Keep changes focused and review the complete diff before committing.
- Preserve ARP Contract semantics and AUR independence; do not duplicate presentation capabilities.
- Distinguish design proposals from implemented and verified behavior.
- Maintain the required English and Spanish documentation and update the documentation index and changelog when applicable.
- Keep local IDE settings untracked and avoid unrelated changes.
- Submit changes for review through a pull request, including scope, verification evidence and known limitations.

## Verification

For documentation changes, review the affected files, run `git diff --check` before staging and `git diff --cached --check` after staging, and verify local links and bilingual consistency. Check documented commands from an independent clean checkout before release.

There is currently no build, dependency installation or functional test suite. Technical foundation work must establish reproducible tooling and appropriate tests before executable capabilities are claimed. Prefer isolated Docker execution and locked dependencies when that tooling is introduced.
