<!-- documentation-engine:start -->
# BPT JWE Tool <!-- platform-brand:start --><img align="right" src="docs/assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

## Resumen Ejecutivo

Herramienta de línea de comandos para preparar mensajes JWE destinados a los servicios de Cash-In y Cash-Out y procesar mensajes JWE recibidos. Permite generar pares de llaves, guardar la configuración del cliente y cifrar o descifrar mensajes. El intercambio de mensajes con los servicios bancarios ocurre fuera del alcance demostrado de la herramienta.

### Para Quien Es

Para equipos integradores que necesitan preparar mensajes cifrados para el banco o procesar mensajes recibidos.

## Funcionalidades

- Generar pares de llaves RSA y ECDSA y guardarlos en un directorio local.
- Configurar el identificador del cliente y las rutas de llaves del cliente y del banco.
- Cifrar un archivo JSON y guardar el mensaje JWE o mostrarlo en la consola.
- Procesar un mensaje JWE recibido y guardar el contenido obtenido o mostrarlo en la consola.

## Referencia Tecnica

| Categoria | Tecnologia / framework | Version demostrada | Uso principal |
| --- | --- | --- | --- |
| Lenguaje | C# | No declarada | Implementación de la herramienta |
| Runtime | .NET | `net8.0` y `net10.0` | Ejecución y empaquetado |
| Interfaz CLI | System.CommandLine | `2.0.0-beta4.22272.1` | Comandos y opciones |
| JWE | Microsoft.IdentityModel.JsonWebTokens | `6.31.0` | Creación y validación de mensajes |

### Documentacion

- [Arquitectura](docs/ARCHITECTURE.md)
- [Gobierno del repositorio](.github/governance.yml)
- [Comunicaciones](docs/COMMUNICATIONS.md)
- [Infraestructura](docs/INFRASTRUCTURE.md)
- [Dependencias](docs/DEPENDENCIES.md)
## SetUp

**Prerrequisitos:** SDK de .NET compatible con uno de los destinos del proyecto.

### Configuracion

Genera las llaves del cliente en un directorio local protegido:

```sh
dotnet run -- generate-keys --output-dir ./keys
```

El comando `configure` requiere un identificador de cliente y las rutas a las llaves privadas del cliente y a las llaves públicas del banco. Acepta `--environment`; si se omite, usa `Development`. No incluyas llaves privadas ni credenciales en el repositorio. Antes de cifrar o descifrar, deben estar disponibles `appsettings.json`, el archivo de configuración del ambiente seleccionado y las llaves indicadas.

### Instalacion Y Ejecucion

Para empaquetar e instalar la herramienta globalmente desde el directorio de salida del paquete:

```sh
dotnet pack
dotnet tool install --global --add-source ./nupkg BPT.JWE.Tool
```

El comando instalado es `bpt-jwe`. Sus operaciones son `generate-keys`, `configure`, `encrypt` y `decrypt`; `encrypt` y `decrypt` requieren `--input` y aceptan `--output` y `--environment`.

## Cobertura del perfil ligero
Revisión: `973d3eab5fef4848b2105c137af4b7aaadd81932`. Archivos incluidos: 10 de 36 en inventario.
<!-- documentation-engine:end -->
