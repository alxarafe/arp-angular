# ARP Angular

[Español](README_es.md)

ARP Angular is intended to be a reference client application for the Alxarafe Resource Platform (ARP), built with Angular and using Angular UI Runtime (AUR) for declarative presentation.

## Project status

The repository establishes the architectural and documentation baseline before implementation. The preferred direction is an executable client application; no executable release is available yet. Framework-independent client logic should remain separate from Angular and AUR. Initial integration tests will determine whether extracting a reusable TypeScript library, provisionally named `arp-client`, is justified.

## Place in the ecosystem

- [ARP Contract](https://github.com/alxarafe/arp-contract) defines technology-independent resource and operation semantics.
- ARP Angular is intended to consume compatible backends and adapt supported resources to AUR.
- [Angular UI Runtime (AUR)](https://github.com/alxarafe/angular-ui-runtime) provides independent declarative presentation infrastructure.
- A possible `arp-client` core could serve Angular, React or Vue clients without depending on their presentation frameworks. It does not exist yet.

Backends retain authoritative authorization and server-side operations. AUR remains independent of ARP. See the [proposed client distribution decision](docs/architecture/adr/0001-angular-client-distribution.md).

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
