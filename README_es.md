# ARP Angular

[English](README.md)

ARP Angular es la futura biblioteca de integración cliente con Angular de Alxarafe Resource Platform (ARP). Su propósito es conectar recursos y operaciones empresariales definidos mediante contratos con interfaces declarativas reutilizables, evitando que cada aplicación consumidora implemente por separado la misma integración.

## Estado del proyecto

El repositorio se encuentra en fase inicial de diseño. Contiene documentación, no una biblioteca ejecutable. El paquete npm previsto es `@alxarafe/arp-angular`; todavía no existe un paquete publicado, una API estable, un procedimiento de instalación ni un ejemplo ejecutable.

## Papel en el ecosistema

- [ARP Contract](https://github.com/alxarafe/arp-contract) define la semántica de recursos y operaciones independiente de la tecnología.
- ARP Angular pretende interpretar esos contratos y coordinar operaciones cliente contra backends compatibles.
- [Angular UI Runtime (AUR)](https://github.com/alxarafe/angular-ui-runtime) proporciona infraestructura independiente de presentación declarativa, incluidos formularios, grids y edición. ARP Angular pretende consumirla en lugar de duplicarla.
- Las aplicaciones consumidoras son responsables de sus procesos y comportamiento específicos. Los backends conservan la responsabilidad sobre la autorización efectiva y las operaciones empresariales del servidor.

AUR no requiere ARP. ARP Angular no es una aplicación ERP ni un motor backend. Estos límites describen el diseño previsto, no funcionalidades implementadas.

## Primeros pasos

Por ahora, Git es suficiente para obtener y consultar la documentación:

```bash
git clone https://github.com/alxarafe/arp-angular.git
cd arp-angular
```

Las versiones de Angular y AUR, las revisiones contractuales, las herramientas de compilación y los ejemplos ejecutables se establecerán durante la fundación técnica.

## Documentación

- [Índice documental (English)](docs/README.md)
- [Arquitectura y responsabilidades (English)](docs/architecture/README.md)
- [Normas del repositorio (English)](AGENTS.md)
- [Contribución (English)](CONTRIBUTING.md)
- [Registro de cambios (English)](CHANGELOG.md)

Licencia: [Apache 2.0](LICENSE).
