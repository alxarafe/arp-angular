# Architecture

This document records the intended architectural boundaries of ARP Angular. It is a design baseline, not a description of implemented software or a normative extension of ARP Contract.

## Context and dependency direction

```mermaid
flowchart TD
    Consumer[Consumer application] --> Client[ARP Angular - planned]
    Client --> AUR[Angular UI Runtime]
    Client --> Backend[Compatible ARP backend]
    Client -. conforms to .-> Contract[ARP Contract]
    Backend -. conforms to .-> Contract
```

Arrows indicate intended usage or contractual conformance, not an existing package dependency graph. AUR remains independent of ARP and can be used without this library.

## Responsibility boundaries

| Area | Responsible party |
| --- | --- |
| Resource and operation semantics | ARP Contract |
| Client interpretation of ARP metadata and coordination of operations | ARP Angular |
| Declarative forms, grids, editing and visual presentation | AUR |
| Authoritative validation, authorization, persistence and server-side operations | Compatible backend |
| Application-specific workflows and composition | Consumer application |

ARP Angular should translate supported ARP metadata into the public consumption model of AUR. It should reuse existing AUR capabilities rather than implement parallel widgets, editing mechanisms or theme systems. Generic presentation gaps should be evaluated in AUR without introducing ARP-specific dependencies into its core.

## Contract and operation boundaries

The client must preserve the semantics of the selected ARP contract revision, including resource identity, supported operations and value representations. It must not infer support for operations merely because a presentation component exists. Client-side validation and visibility controls may improve usability but cannot replace backend enforcement.

The library should target compatible backend contracts rather than depend on the internal implementation of a particular PHP, Java or .NET runtime. Compatibility must be established through evidence for each supported profile; common contract ancestry alone does not establish interoperability or feature parity.

## Consumer boundaries

The integration library is not an ERP application. Consumers own application-specific composition, navigation and business workflows. Reusable integration behavior belongs in the library when justified by actual consumer needs; presentation behavior belongs in AUR when it is independent of ARP.

## Decisions deferred to technical foundation

- Angular and AUR versions and supported contract revisions.
- Transport profiles, authentication integration and error handling contracts.
- Public TypeScript API, package layout and metadata adaptation mechanisms.
- Build tooling, dependency locking, executable examples and interoperability tests.

These decisions require inspection of the actual contracts, public AUR APIs and backend capabilities. No package or implementation is introduced by this document.
