<!-- documentation-engine:start -->
# Módulos y flujos de BPT JWE Tool <!-- platform-brand:start --><img align="right" src="../assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

[Volver a arquitectura](../ARCHITECTURE.md) | [README](../../README.md)

## Modulos Y Flujos

| Modulo | Responsabilidad | Flujos |
| --- | --- | --- |
| [MOD-01 Operación de consola](#mod-01-operacion-de-consola) | Coordinar operaciones locales para generar llaves, configurar el cliente y procesar mensajes JWE | [FLOW-01 Generar llaves](#flow-01-generar-llaves), [FLOW-02 Configurar cliente](#flow-02-configurar-cliente), [FLOW-03 Cifrar mensaje](#flow-03-cifrar-mensaje), [FLOW-04 Descifrar mensaje](#flow-04-descifrar-mensaje) |

## MOD-01 - Operación de consola

Agrupa los comandos locales y el procesamiento que estos solicitan. Los resultados se muestran en consola o se guardan en rutas locales indicadas por el usuario.

### Flujos Del Modulo

| Flujo | Disparador | Resultado |
| --- | --- | --- |
| [FLOW-01 Generar llaves](#flow-01-generar-llaves) | El usuario solicita generar llaves | Pares RSA y ECDSA guardados en el directorio indicado |
| [FLOW-02 Configurar cliente](#flow-02-configurar-cliente) | El usuario proporciona opciones de configuración | Archivo de configuración del ambiente seleccionado |
| [FLOW-03 Cifrar mensaje](#flow-03-cifrar-mensaje) | El usuario solicita cifrar un JSON | Mensaje JWE mostrado o guardado localmente |
| [FLOW-04 Descifrar mensaje](#flow-04-descifrar-mensaje) | El usuario proporciona un JWE o una entrada de archivo | Contenido obtenido, mostrado o guardado localmente |

### FLOW-01 - Generar llaves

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

#### Reglas De Negocio

- RN-01: La operación genera un par RSA y un par ECDSA.
- RN-02: Si no se indica directorio de salida, se utiliza `./keys`.

#### Excepciones Y Casos Alternativos

| Condicion | Manejo observable | Resultado |
| --- | --- | --- |
| Falla la generación o escritura de llaves | Se informa el error en la consola | No se confirma la generación |

### FLOW-02 - Configurar cliente

**Objetivo:** Guardar el identificador del cliente y las rutas de las llaves necesarias para las operaciones JWE.

**Entrada y precondiciones:** Se requiere un identificador, las rutas de dos llaves privadas del cliente y las rutas de dos llaves públicas del banco. Si se omite el ambiente, se usa `Development`; el selector distingue `Production` para guardar la configuración de ese ambiente.

**Resultado:** Se guarda la configuración en el archivo asociado al ambiente seleccionado.

#### Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant CLI as Herramienta de consola
    participant FS as Sistema de archivos local
    Usuario->>CLI: Proporciona identificador, rutas de llaves y ambiente
    CLI->>CLI: Construye la configuración del cliente
    CLI->>FS: Escribe el archivo del ambiente seleccionado
    CLI-->>Usuario: Informa el archivo escrito
```

#### Reglas De Negocio

- RN-01: La operación requiere el identificador y las rutas de llaves.
- RN-02: Si no se indica ambiente, se selecciona `Development`.

#### Excepciones Y Casos Alternativos

No comprobable con la evidencia disponible para errores específicos de escritura de la configuración.

### FLOW-03 - Cifrar mensaje

**Objetivo:** Preparar un mensaje JWE a partir de un archivo JSON para el intercambio externo.

**Entrada y precondiciones:** Archivo JSON de entrada, configuración del ambiente y llaves disponibles. Se puede indicar una ruta de salida.

**Resultado:** El mensaje JWE se guarda en la ruta indicada o se muestra en la consola.

#### Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant CLI as Herramienta de consola
    participant FS as Sistema de archivos local
    participant JWE as Procesamiento JWE
    Usuario->>CLI: Solicita cifrado e indica un archivo de entrada
    CLI->>FS: Lee la configuración y las llaves
    CLI->>CLI: Comprueba los datos requeridos
    CLI->>FS: Lee el JSON de entrada
    CLI->>JWE: Solicita preparar el mensaje JWE
    alt Se indicó una ruta de salida
        CLI->>FS: Guarda el mensaje JWE
    else No se indicó una ruta de salida
        CLI-->>Usuario: Muestra el mensaje JWE
    end
```

#### Reglas De Negocio

- RN-01: El procesamiento requiere que estén presentes los valores de configuración del cliente.
- RN-02: La salida se guarda en un archivo si se proporciona una ruta; en otro caso se muestra en consola.
- RN-03: Se requiere la configuración general y la correspondiente al ambiente seleccionado.

#### Excepciones Y Casos Alternativos

| Condicion | Manejo observable | Resultado |
| --- | --- | --- |
| Falta configuración o no es válida | Se informa un error en la consola | No se confirma una salida cifrada |
| Ocurre otra excepción durante el procesamiento | Se informa el error en la consola | No se confirma el cifrado |

### FLOW-04 - Descifrar mensaje

**Objetivo:** Procesar un mensaje JWE recibido y obtener su contenido.

**Entrada y precondiciones:** Mensaje JWE directo o archivo de entrada, configuración del ambiente y llaves disponibles. Se puede indicar una ruta de salida.

**Resultado:** El contenido obtenido se guarda en la ruta indicada o se muestra en la consola.

#### Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant CLI as Herramienta de consola
    participant FS as Sistema de archivos local
    participant JWE as Procesamiento JWE
    Usuario->>CLI: Proporciona un JWE o una entrada de archivo
    CLI->>FS: Lee la configuración y las llaves
    CLI->>CLI: Comprueba los datos requeridos
    alt La entrada se interpreta como ruta de archivo
        CLI->>FS: Lee y recorta el contenido
    else La entrada se interpreta como JWE directo
        CLI->>CLI: Recorta el valor recibido
    end
    CLI->>JWE: Valida y procesa el mensaje
    alt Se indicó una ruta de salida
        CLI->>FS: Guarda el contenido obtenido
    else No se indicó una ruta de salida
        CLI-->>Usuario: Muestra el contenido formateado
    end
```

#### Reglas De Negocio

- RN-01: El procesamiento comprueba emisor, audiencia, firma y vigencia, además de requerir las llaves configuradas.
- RN-02: El resultado se guarda en un archivo si se proporciona una ruta; en otro caso se muestra en consola.
- RN-03: Si el mensaje no es válido o no contiene el dato esperado, se informa el error correspondiente.

#### Excepciones Y Casos Alternativos

| Condicion | Manejo observable | Resultado |
| --- | --- | --- |
| Falta configuración o no es válida | Se informa un error en la consola | No se confirma el descifrado |
| El mensaje no es válido u ocurre otra excepción durante el procesamiento | Se informa el error en la consola | No se confirma el contenido obtenido |

## Flujo De Datos

El usuario proporciona opciones y archivos locales. La herramienta lee la configuración y las llaves para generar pares de llaves o procesar mensajes JWE; los resultados se muestran o se escriben localmente. No se demuestra un canal de red en estos flujos.

```mermaid
flowchart LR
    Usuario -->|opciones y archivos| CLI[Herramienta de consola]
    CLI -->|lee y escribe| FS[Sistema de archivos local]
    CLI -->|solicita preparación o procesamiento| JWE[Procesamiento JWE]
    JWE -->|resultado| CLI
    CLI -->|muestra resultados| Usuario
```

[Volver a arquitectura](../ARCHITECTURE.md)

## Navegación documental

- [Visión y estructura](vision.md)
- [Vistas C4](c4.md)
- [Operación y controles](operations.md)
<!-- documentation-engine:end -->
