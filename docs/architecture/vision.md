<!-- documentation-engine:start -->
# Visión y estructura de BPT JWE Tool <!-- platform-brand:start --><img align="right" src="../assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

[Volver a arquitectura](../ARCHITECTURE.md) | [README](../../README.md)

## Descripción de la arquitectura

Aplicación de consola que recibe opciones y archivos locales, valida que la configuración del cliente contenga los datos requeridos y procesa mensajes JWE. Incluye operaciones para generar llaves, guardar configuración, cifrar un JSON y descifrar un mensaje recibido.

El propósito de los mensajes está relacionado con los servicios de Cash-In y Cash-Out. No se observa en la evidencia suministrada un transporte HTTP ni una conexión directa con esos servicios; el intercambio de los mensajes queda fuera del límite demostrado.

## Servicios HTTP Observados

Contratos y llamadas declarados en el codigo; no acreditan disponibilidad en ejecucion.

| Direccion | Metodo | Ruta / URL observada | Descripcion | Resolucion |
| --- | --- | --- | --- | --- |

No se verificaron operaciones HTTP con metodo resoluble en el inventario estatico. No demuestra ausencia de API.

## Límites y dependencias

| Límite / dependencia | Responsabilidad |
| --- | --- |
| Interfaz de consola | Recibir comandos, opciones y rutas de entrada y salida |
| Configuración local | Leer la configuración del cliente y las rutas de llaves |
| Procesamiento JWE | Crear mensajes cifrados y validar y descifrar mensajes recibidos |
| Almacenamiento local | Leer archivos de entrada y llaves; guardar configuración, llaves generadas y resultados |

## Tecnologías y dependencias

| Tecnología | Versión demostrada | Función |
| --- | --- | --- |
| .NET | `net8.0` y `net10.0` como destinos | Ejecución y empaquetado de la aplicación |
| System.CommandLine | `2.0.0-beta4.22272.1` | Comandos y opciones de consola |
| Microsoft.IdentityModel.JsonWebTokens | `6.31.0` | Creación y validación de mensajes JWE |
| Microsoft.IdentityModel.Tokens | `6.31.0` | Credenciales criptográficas y parámetros de validación |
| System.Security.Cryptography | Parte del runtime .NET; versión no declarada | Operaciones con llaves RSA y ECDSA |

La configuración de cifrado usa una llave pública RSA para cifrar y una llave privada ECDSA del cliente para firmar. Para procesar respuestas, usa la llave privada RSA del cliente y la llave pública ECDSA del banco; además, valida emisor, audiencia, firma y vigencia del token. No se infiere que estas operaciones verifiquen el intercambio con un servicio remoto.

[Volver a arquitectura](../ARCHITECTURE.md)

## Navegación documental

- [Vistas C4](c4.md)
- [Módulos y flujos](modules.md)
- [Operación y controles](operations.md)
<!-- documentation-engine:end -->
