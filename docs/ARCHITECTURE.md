<!-- documentation-engine:start -->
# Arquitectura de BPT JWE Tool <!-- platform-brand:start --><img align="right" src="assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

La herramienta es una aplicación de consola .NET para generar llaves y procesar mensajes JWE. El usuario invoca comandos locales; el envío y la recepción de mensajes con los servicios bancarios no forman parte del transporte demostrado. Las páginas siguientes describen la estructura observada, los flujos locales y los límites operativos.

Proposito, capacidades y uso: [README](../README.md).

## Índice

| Área | Contenido |
| --- | --- |
| [Visión y estructura](architecture/vision.md) | Descripción, alcance, tecnologías y dependencias |
| [Vistas C4](architecture/c4.md) | Contexto, contenedores y componentes |
| [Módulos y flujos](architecture/modules.md) | Responsabilidades, secuencias, reglas y excepciones |
| [Operación y controles](architecture/operations.md) | Despliegue, seguridad, observabilidad y resiliencia |
| [Contrato HTTP (OpenAPI)](openapi.yaml) | Operaciones HTTP observadas y validadas |
| [Contrato de eventos (AsyncAPI)](asyncapi.yaml) | Contrato de mensajería declarado y validado |
| [Servicios de aplicación](application.yaml) | Catálogo generado de servicios internos |
<!-- documentation-engine:end -->

## Infraestructura y dependencias

- [Comunicaciones](COMMUNICATIONS.md)
- [Infraestructura y datos](INFRASTRUCTURE.md)
- [Dependencias](DEPENDENCIES.md)
