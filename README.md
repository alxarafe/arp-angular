# ARP Angular

[Español](README_es.md)

ARP Angular is the planned Angular client integration library for the Alxarafe Resource Platform (ARP). Its purpose is to connect contract-defined business resources and operations to reusable declarative interfaces, without requiring each consumer application to implement the same integration independently.

## Project status

This repository is at the initial design stage. It contains documentation, not an executable library. The planned npm package is `@alxarafe/arp-angular`; no package, stable API, installation procedure or runnable example is available yet.

## Place in the ecosystem

- [ARP Contract](https://github.com/alxarafe/arp-contract) defines technology-independent resource and operation semantics.
- ARP Angular is intended to interpret those contracts and coordinate client operations against compatible backends.
- [Angular UI Runtime (AUR)](https://github.com/alxarafe/angular-ui-runtime) provides the independent declarative presentation infrastructure, including forms, grids and editing capabilities. ARP Angular is intended to consume it rather than duplicate it.
- Consumer applications own application-specific workflows and behavior. Backends remain responsible for authoritative authorization and server-side business operations.

AUR does not require ARP. ARP Angular is not itself an ERP application or a backend runtime. These boundaries describe the intended design, not implemented functionality.

## Getting started

For now, Git is sufficient to obtain and inspect the documentation:

```bash
git clone https://github.com/alxarafe/arp-angular.git
cd arp-angular
```

Angular and AUR versions, contract revisions, build tooling and executable examples will be established during technical foundation work.

## Documentation

- [Documentation index](docs/README.md)
- [Architecture and responsibility boundaries](docs/architecture/README.md)
- [Repository instructions](AGENTS.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)

License: [Apache 2.0](LICENSE).
