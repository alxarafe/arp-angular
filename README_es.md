# ARP Angular

[English](README.md)

ARP Angular pretende ser una aplicación cliente de referencia de Alxarafe Resource Platform (ARP), desarrollada con Angular y utilizando Angular UI Runtime (AUR) para la presentación declarativa.

## Estado del proyecto

El repositorio establece las bases arquitectónicas y documentales previas a la implementación. La opción preferente es una aplicación cliente ejecutable; todavía no existe una versión ejecutable publicada. La lógica cliente independiente del framework deberá mantenerse separada de Angular y AUR. Las primeras pruebas de integración determinarán si se justifica extraer una biblioteca TypeScript reutilizable, denominada provisionalmente `arp-client`.

## Papel en el ecosistema

- [ARP Contract](https://github.com/alxarafe/arp-contract) define la semántica de recursos y operaciones independiente de la tecnología.
- ARP Angular pretende consumir backends compatibles y adaptar los recursos soportados a AUR.
- [Angular UI Runtime (AUR)](https://github.com/alxarafe/angular-ui-runtime) proporciona infraestructura independiente de presentación declarativa.
- Un posible núcleo `arp-client` podría servir a clientes Angular, React o Vue sin depender de sus frameworks de presentación. Todavía no existe.

Los backends conservan la autoridad sobre la autorización y las operaciones del servidor. AUR permanece independiente de ARP. Véase la [propuesta de distribución del cliente (English)](docs/architecture/adr/0001-angular-client-distribution.md).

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
