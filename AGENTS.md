# Repository instructions

## Documentation governance

- English is canonical. Maintain Spanish README, product introduction, prerequisites, installation, quick start and basic usage when applicable. Identify English-only links from Spanish pages.
- Preserve valid translations and mirror relative paths under `docs/public/en` and `docs/public/es` when public guides are introduced. Do not create placeholder translations or guides for nonexistent functionality.
- Explain purpose, capabilities, limitations and reproducible setup before implementation details. Distinguish planned functionality, implemented behavior and published releases.
- Keep public guides separate from architecture, contracts, historical records and QA evidence. Preserve historical evidence and normative contract semantics.
- Maintain README files, documentation indexes, `llms.txt`, changelog and contribution guidance as applicable.
- Verify documented commands and local links from an independent clean checkout before release. Prefer Docker and locked dependencies when technical tooling exists; do not alter unrelated resources.
- Read actual source before documenting behavior. Do not claim unverified features or parity with other runtimes.

## Repository boundaries

- Preserve the independence of ARP Contract and AUR. Do not duplicate AUR presentation capabilities in the client application.
- Keep contract interpretation and backend communication independent of Angular and AUR. Keep presentation adaptation and application-specific behavior outside that core, and authoritative authorization in backends.
- Treat the reference application as the preferred direction; extraction of a separate client package requires integration evidence and an explicit decision.
- Do not introduce implementation, dependencies or version pins as part of documentation-only work.
- Keep local IDE and editor configuration untracked. Preserve shared project configuration such as `.editorconfig` when introduced.
