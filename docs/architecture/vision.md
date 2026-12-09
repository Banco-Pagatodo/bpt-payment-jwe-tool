<!-- documentation-engine:start -->
# Visión y estructura de BPT JWE Tool <!-- platform-brand:start --><img align="right" src="../assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

[Volver a arquitectura](../ARCHITECTURE.md) | [README](../../README.md)

## Descripcion De La Arquitectura

Aplicación de consola que recibe opciones y archivos locales para generar llaves, guardar la configuración del cliente y procesar mensajes JWE. El cifrado prepara mensajes para un intercambio con los servicios bancarios y el descifrado procesa mensajes recibidos. No se demuestra una conexión de red con esos servicios; el intercambio queda fuera del límite observado.

## Servicios HTTP Observados

Contratos y llamadas declarados en el codigo; no acreditan disponibilidad en ejecucion.

| Direccion | Metodo | Ruta / URL observada | Descripcion | Resolucion |
| --- | --- | --- | --- | --- |

No se verificaron operaciones HTTP con metodo resoluble en el inventario estatico. No demuestra ausencia de API.

## Limites Y Dependencias

| Limite / dependencia | Responsabilidad |
| --- | --- |
| Interfaz de consola | Recibir comandos, opciones y rutas de entrada y salida |
| Configuración local | Leer la configuración del cliente y las rutas de llaves |
| Procesamiento JWE | Crear y validar mensajes JWE y obtener su contenido |
| Sistema de archivos local | Leer entradas y llaves; guardar configuración, llaves generadas y resultados |

## Tecnologias Y Dependencias

| Tecnologia | Version demostrada | Funcion |
| --- | --- | --- |
| .NET | `net8.0` y `net10.0` como destinos | Ejecución y empaquetado |
| System.CommandLine | `2.0.0-beta4.22272.1` | Comandos y opciones de consola |
| Microsoft.IdentityModel.JsonWebTokens | `6.31.0` | Creación y validación de mensajes JWE |
| Microsoft.IdentityModel.Tokens | `6.31.0` | Credenciales criptográficas y parámetros de validación |
| System.Security.Cryptography | Parte del runtime .NET; versión no declarada | Operaciones con llaves RSA y ECDSA |

Para cifrar se utiliza la llave pública RSA del banco y la llave privada ECDSA del cliente. El procesamiento de mensajes recibidos utiliza la llave privada RSA del cliente y la llave pública ECDSA del banco, además de validar emisor, audiencia, firma y vigencia. Estas operaciones no verifican por sí mismas el intercambio con un servicio remoto.

[Volver a arquitectura](../ARCHITECTURE.md)

## Navegación documental

- [Vistas C4](c4.md)
- [Módulos y flujos](modules.md)
- [Operación y controles](operations.md)
<!-- documentation-engine:end -->
