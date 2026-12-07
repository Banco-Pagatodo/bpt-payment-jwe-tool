<!-- documentation-engine:start -->
# Módulos y flujos de BPT JWE Tool <!-- platform-brand:start --><img align="right" src="../assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

[Volver a arquitectura](../ARCHITECTURE.md) | [README](../../README.md)

## Módulos y flujos

| Módulo | Responsabilidad | Flujos |
| --- | --- | --- |
| [MOD-01 Operación CLI](#mod-01-operacion-cli) | Coordinar comandos locales para llaves, configuración y mensajes JWE | [FLOW-01 Generar llaves](#flow-01-generar-llaves), [FLOW-02 Configurar cliente](#flow-02-configurar-cliente), [FLOW-03 Cifrar mensaje](#flow-03-cifrar-mensaje), [FLOW-04 Descifrar mensaje](#flow-04-descifrar-mensaje) |

## MOD-01 Operación CLI

Agrupa los comandos locales y el procesamiento que estos solicitan. Los resultados se muestran en consola o se guardan en rutas locales indicadas por el usuario.

### Flujos del módulo

| Flujo | Disparador | Resultado |
| --- | --- | --- |
| [FLOW-01 Generar llaves](#flow-01-generar-llaves) | El usuario solicita generar llaves | Pares RSA y ECDSA guardados en el directorio indicado |
| [FLOW-02 Configurar cliente](#flow-02-configurar-cliente) | El usuario proporciona opciones de configuración | Archivo de configuración del ambiente seleccionado |
| [FLOW-03 Cifrar mensaje](#flow-03-cifrar-mensaje) | El usuario solicita cifrar un archivo JSON | Mensaje JWE mostrado o guardado |
| [FLOW-04 Descifrar mensaje](#flow-04-descifrar-mensaje) | El usuario proporciona un JWE o una ruta de entrada | Contenido descifrado mostrado o guardado |

### FLOW-01 Generar llaves

**Objetivo:** Crear pares de llaves RSA y ECDSA para la configuración del cliente.

**Entrada y precondiciones:** Directorio de salida opcional; si se omite, se usa `./keys`.

**Resultado:** Se escriben los archivos de llaves privadas y públicas RSA y ECDSA en el directorio indicado.

#### Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant CLI as Herramienta de consola
    participant FS as Sistema de archivos local
    Usuario->>CLI: Solicita generar llaves e indica directorio
    CLI->>FS: Crea el directorio de salida
    CLI->>FS: Escribe las llaves privadas y públicas
    CLI-->>Usuario: Informa la ubicación de las llaves
```

#### Reglas de negocio

- RN-01: El comando genera un par RSA y un par ECDSA.
- RN-02: Si no se indica directorio, se utiliza `./keys`.

#### Excepciones y casos alternativos

| Condición | Manejo observable | Resultado |
| --- | --- | --- |
| Falla la generación o escritura de llaves | El comando captura la excepción e informa el error | No se confirma la generación |

### FLOW-02 Configurar cliente

**Objetivo:** Guardar el identificador del cliente y las rutas de las llaves necesarias para las operaciones JWE.

**Entrada y precondiciones:** Se requieren un identificador, las rutas a dos llaves privadas del cliente y las rutas a dos llaves públicas del banco. El ambiente acepta `Development` o `Production`; por defecto se usa `Development`.

**Resultado:** Se serializa la configuración en el archivo asociado al ambiente seleccionado.

#### Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant CLI as Herramienta de consola
    participant FS as Sistema de archivos local
    Usuario->>CLI: Proporciona identificador, rutas y ambiente
    CLI->>CLI: Construye la configuración del cliente
    CLI->>FS: Escribe el archivo del ambiente seleccionado
    CLI-->>Usuario: Informa el archivo escrito
```

#### Reglas de negocio

- RN-01: El comando exige los valores de las opciones de identificador y rutas de llaves.
- RN-02: Si no se indica ambiente, selecciona `Development`.

#### Excepciones y casos alternativos

No se observan rutas alternativas explícitas para errores de escritura de la configuración.

### FLOW-03 Cifrar mensaje

**Objetivo:** Cifrar un JSON de entrada para producir un mensaje destinado al intercambio con el banco.

**Entrada y precondiciones:** Archivos de configuración requeridos, llaves disponibles y un archivo JSON de entrada. La salida puede especificarse como archivo.

**Resultado:** Se genera un mensaje JWE que se guarda en la ruta indicada o se muestra en consola.

#### Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant CLI as Herramienta de consola
    participant FS as Sistema de archivos local
    participant JWE as Procesamiento JWE
    Usuario->>CLI: Solicita cifrado con archivo de entrada
    CLI->>FS: Lee configuración y archivos de llaves
    CLI->>CLI: Comprueba que los datos requeridos estén presentes
    CLI->>FS: Lee el JSON de entrada
    CLI->>JWE: Solicita crear el mensaje JWE
    alt Se indicó una ruta de salida
        CLI->>FS: Guarda el mensaje JWE
    else No se indicó una ruta de salida
        CLI-->>Usuario: Muestra el mensaje JWE
    end
```

#### Reglas de negocio

- RN-01: El procesamiento requiere que los valores de configuración del cliente estén presentes.
- RN-02: La salida se escribe en un archivo si se proporciona una ruta; en otro caso se muestra en consola.
- RN-03: El comando carga `appsettings.json` y el archivo del ambiente seleccionado.

#### Excepciones y casos alternativos

| Condición | Manejo observable | Resultado |
| --- | --- | --- |
| Configuración ausente o inválida | Informa un error y termina el flujo del comando | No se produce una salida cifrada confirmada |
| Ocurre otra excepción durante el procesamiento | El comando captura la excepción e informa el error | No se confirma el cifrado |

### FLOW-04 Descifrar mensaje

**Objetivo:** Procesar un mensaje JWE recibido y obtener su contenido.

**Entrada y precondiciones:** Archivos de configuración requeridos, llaves disponibles y un JWE directo o leído desde un archivo. La salida puede especificarse como archivo.

**Resultado:** El contenido descifrado se guarda en la ruta indicada o se muestra en consola.

#### Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant CLI as Herramienta de consola
    participant FS as Sistema de archivos local
    participant JWE as Procesamiento JWE
    Usuario->>CLI: Proporciona un JWE o una ruta de entrada
    CLI->>FS: Lee configuración y archivos de llaves
    CLI->>CLI: Comprueba que los datos requeridos estén presentes
    alt La entrada se interpreta como ruta de archivo
        CLI->>FS: Lee y recorta el contenido del archivo
    else La entrada se interpreta como JWE directo
        CLI->>CLI: Recorta el valor recibido
    end
    CLI->>JWE: Valida y descifra el mensaje
    alt Se indicó una ruta de salida
        CLI->>FS: Guarda el contenido descifrado
    else No se indicó una ruta de salida
        CLI-->>Usuario: Muestra el contenido formateado
    end
```

#### Reglas de negocio

- RN-01: La validación exige audiencia, expiración, emisor, audiencia, firma y vigencia, además de las llaves configuradas.
- RN-02: El resultado se guarda en un archivo si se proporciona una ruta; en otro caso se muestra en consola.
- RN-03: Si el token no es válido, el procesamiento informa el error; si no contiene el dato esperado, se informa que no se encontró el contenido.

#### Excepciones y casos alternativos

| Condición | Manejo observable | Resultado |
| --- | --- | --- |
| Configuración ausente o inválida | Informa un error y termina el flujo del comando | No se confirma el descifrado |
| Token inválido u ocurre otra excepción durante el procesamiento | El comando captura la excepción e informa el error | No se confirma el contenido descifrado |

## Flujo de datos

Los comandos leen opciones y archivos locales. El cifrado toma el contenido JSON y la configuración criptográfica para crear un JWE; el descifrado valida el mensaje y obtiene su contenido. Los resultados se muestran o se escriben localmente. No se observa persistencia distinta de los archivos gestionados por los comandos ni un canal de red.

```mermaid
flowchart LR
    Usuario -->|opciones y archivos| CLI[Herramienta de consola]
    CLI -->|lee y escribe| FS[Sistema de archivos local]
    CLI -->|solicita cifrado o descifrado| JWE[Procesamiento JWE]
    JWE -->|resultado| CLI
    CLI -->|muestra resultados| Usuario
```

[Volver a arquitectura](../ARCHITECTURE.md)

## Navegación documental

- [Visión y estructura](vision.md)
- [Vistas C4](c4.md)
- [Operación y controles](operations.md)
<!-- documentation-engine:end -->
