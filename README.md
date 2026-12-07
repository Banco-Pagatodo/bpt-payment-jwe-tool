<!-- documentation-engine:start -->
# BPT JWE Tool <!-- platform-brand:start --><img align="right" src="docs/assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

## Resumen Ejecutivo

Herramienta de línea de comandos para preparar mensajes JWE dirigidos a los servicios de Cash-In y Cash-Out y procesar mensajes JWE recibidos. Permite generar pares de llaves, configurar los datos del cliente y cifrar o descifrar mensajes; el intercambio con los servicios bancarios ocurre fuera de la herramienta.

### Para Quién Es

Para equipos integradores que necesitan preparar mensajes cifrados para el banco o procesar respuestas recibidas.

## Funcionalidades

- Generar pares de llaves RSA y ECDSA y guardarlos en un directorio indicado.
- Configurar el identificador del cliente y las rutas de sus llaves y las llaves públicas bancarias.
- Cifrar un archivo JSON y guardar el mensaje JWE resultante o mostrarlo en la consola.
- Descifrar un mensaje JWE recibido y guardar el contenido o mostrarlo en la consola.

## Referencia Técnica

| Categoría | Tecnología / framework | Versión demostrada | Uso principal |
| --- | --- | --- | --- |
| Lenguaje | C# | No declarada | Implementación de la herramienta |
| Runtime | .NET | `net8.0` y `net10.0` como destinos del proyecto | Ejecución y empaquetado |
| Interfaz CLI | System.CommandLine | `2.0.0-beta4.22272.1` | Definición de comandos y opciones |
| JWE | Microsoft.IdentityModel.JsonWebTokens | `6.31.0` | Creación y validación de tokens |

### Documentación

- [Arquitectura](docs/ARCHITECTURE.md)
- [Gobierno del repositorio](.github/governance.yml)
- [Comunicaciones](docs/COMMUNICATIONS.md)
- [Infraestructura](docs/INFRASTRUCTURE.md)
- [Dependencias](docs/DEPENDENCIES.md)
## SetUp

**Prerrequisitos:** SDK de .NET compatible con uno de los destinos del proyecto y las dependencias NuGet declaradas.

### Configuración

Genera las llaves del cliente en un directorio local protegido:

```sh
dotnet run -- generate-keys --output-dir ./keys
```

El comando `configure` requiere un identificador de cliente, las rutas a las llaves privadas del cliente y las llaves públicas del banco. Su opción `--environment` acepta `Development` o `Production` y usa `Development` si no se especifica. No incluyas llaves privadas ni credenciales en el repositorio.

Los comandos de cifrado y descifrado cargan `appsettings.json` y `appsettings.{environment}.json`. `configure` guarda la configuración en el archivo específico del ambiente; verifica que ambos archivos requeridos estén disponibles antes de cifrar o descifrar.

### Instalación Y Ejecución

Para crear el paquete local e instalar la herramienta globalmente desde el directorio configurado:

```sh
dotnet pack
dotnet tool install --global --add-source ./nupkg BPT.JWE.Tool
```

Los comandos disponibles son `generate-keys`, `configure`, `encrypt` y `decrypt`. Para cifrar, `encrypt` recibe `--input` y puede recibir `--output`; para descifrar, `decrypt` recibe `--input` y puede recibir `--output`. Ambos aceptan `--environment`.

## Cobertura del perfil ligero
Revisión: `e6b6b6caeb626beffe6ba09e2c0bff23fdc6b96c`. Archivos incluidos: 9 de 20 en inventario.
<!-- documentation-engine:end -->
