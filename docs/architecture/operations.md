<!-- documentation-engine:start -->
# Operación y controles de BPT JWE Tool <!-- platform-brand:start --><img align="right" src="../assets/platform-pagatodo-logo.png" alt="Banco PagaTodo" width="96" height="96"><!-- platform-brand:end -->

[Volver a arquitectura](../ARCHITECTURE.md) | [README](../../README.md)

## Despliegue y rollback

El proyecto está configurado para empaquetarse como herramienta .NET y colocar el paquete en `nupkg`. La evidencia disponible no describe un workflow de publicación, despliegue remoto ni un procedimiento de rollback.

## Incidentes y soporte

La herramienta informa errores de generación de llaves, cifrado y descifrado en la consola. No se observa un procedimiento operativo de recuperación ni un canal de soporte verificable.

### Contacto de soporte

No comprobable con la evidencia disponible.

## Seguridad

La configuración requiere el identificador del cliente, sus llaves privadas y las llaves públicas del banco. La generación de llaves crea pares RSA y ECDSA. La operación de descifrado valida emisor, audiencia, expiración, vigencia y firma, y requiere las llaves correspondientes. El manejo seguro y la distribución de las llaves privadas quedan bajo responsabilidad del entorno que utiliza la herramienta; no se observa gestión remota de secretos.

No se observa autenticación de red, autorización de servicios, auditoría centralizada ni controles de transporte. La herramienta procesa archivos y mensajes localmente; esto no acredita las condiciones de seguridad de los sistemas con los que se intercambian mensajes.

## Observabilidad

Los comandos comunican resultados y errores mediante la consola. No se observa evidencia de métricas, tracing, alertas o dashboards.

## Resiliencia

No se observan reintentos, circuit breakers ni mecanismos de recuperación de transporte. La herramienta depende de los archivos de configuración y llaves requeridos para procesar mensajes; el intercambio remoto queda fuera del alcance demostrado.

[Volver a arquitectura](../ARCHITECTURE.md)

## Navegación documental

- [Visión y estructura](vision.md)
- [Vistas C4](c4.md)
- [Módulos y flujos](modules.md)
<!-- documentation-engine:end -->
