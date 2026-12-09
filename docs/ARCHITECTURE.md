<!-- documentation-engine:start -->
# Arquitectura de BPT JWE Tool <!-- platform-brand:start --><img align="right" src="assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

BPT JWE Tool es una herramienta de consola para generar llaves y preparar o procesar mensajes JWE mediante archivos y configuración locales. El intercambio con los servicios bancarios no forma parte del flujo de red demostrado aquí. Las páginas siguientes describen la estructura, los módulos y los límites operativos observados.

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
