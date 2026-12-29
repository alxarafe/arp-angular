# ADR 0001: Angular client distribution and framework independence

Status: Proposed — preferred direction agreed; final distribution decision deferred.

## Context

ARP Contract is independent of backend and presentation technologies. AUR provides Angular presentation infrastructure. The original README proposed an npm integration library named `@alxarafe/arp-angular`. Future React or Vue clients should not need Angular or AUR to consume ARP.

## Alternatives

- A: Distribute ARP Angular as an Angular-specific npm integration library. Reusable for Angular consumers, but does not by itself provide a runnable reference client or framework independence.
- B: Build ARP Angular as a reference application consuming AUR. Enables early end-to-end testing, but client logic must not become coupled to Angular.
- C: Separate a framework-independent TypeScript client library (`arp-client`, provisional name) from reference applications. Enables reuse across frameworks, but premature extraction risks speculative APIs and unnecessary layers.

## Preferred direction

Start with B, preserving a boundary that permits C. Keep contract interpretation, backend communication and supported operation coordination independent of Angular and AUR. Keep AUR metadata adaptation, presentation and application workflows outside that core. Backend authorization and validation remain authoritative. Do not duplicate AUR capabilities or extend normative ARP contracts locally.

## Resolution criteria

During the first functional integration tests, inspect actual ARP contracts, backend profiles and AUR public APIs. Establish which client responsibilities are genuinely reusable, verify the boundary with a TypeScript consumer without Angular if extraction is proposed, and document evidence before deciding package boundaries. Verify the available AUR distributions and their consumption requirements; do not assume package names, versions or interchangeability without inspection.

No separate repository, npm package, API, React or Vue application is approved by this proposal. The final distribution decision must be recorded before committing to a public client API or extracting a package. Until then, the reference application is the preferred implementation direction.
