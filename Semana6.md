# ASR's Seguridad

Recuerden el modelo:

Como <**fuente**>, cuando <**estímulo**> dado que <**ambiente**>, quiero <**descripción funcional**> para <**respuesta**>. Esto debe suceder <**medida de a respuesta**>

## ASR-25 Integridad - Tampering:
> Carolina

Como sistema MediSupply, cuando un usuario autenticado intente modificar datos críticos de órdenes o inventario de forma indebida, dado que el sistema opera normalmente, quiero que se detecte el intento, se rechace la modificación y se registre automáticamente en una bitácora inmutable para garantizar integridad y trazabilidad. Esto debe suceder el 100% de las veces.

## ASR-26 Integridad - Tampering:
> Carolina 

Como microservicio MediSupply, cuando reciba un mensaje de otro servicio que haya sido alterado durante la transmisión, dado que el sistema opera normalmente, quiero que se detecte la alteración verificando la integridad mediante firma digital o checksum y se rechace el mensaje, registrando el evento para trazabilidad. Esto debe suceder el 100% de las veces

## ASR-27 Integridad - Denial of Service (DoS):
> Carolina

Como sistema MediSupply, cuando dos o más usuarios intenten modificar simultáneamente la misma orden para forzar inconsistencias o sobrecargar el sistema, dado que este opera normalmente, quiero que se detecte la condición de concurrencia, se confirme solo una transacción válida, se rechacen las demás y se registre el intento para evitar corrupción de datos. Esto debe suceder el 100% de las veces

## ASR-28 Confidencialidad - Suplantación:
> David 

Como MediSuppy, cuando a un cliente institucional se le suplante su identidad y acceda al contenido del pedido dado que el sistema está en operación normal, quiero que este acceso indebido sea detectado en menos de dos segundos y que la sesión sospechosa sea bloqueada. Esto debe ocurrir el 100% de las veces.

## ASR-29 Confidencialidad - Suplantación: 
> David

Como MediSupply, cuando la información de un pedido almacenado sea consultada por un actor no autorizado, dado que el sistema está en operación normal, quiero que se genere una alerta y se registre el acceso en los logs de auditoría en menos de 2 segundos, para detectar violaciones de confidencialidad en los datos almacenados. Esto debe ocurrir el 100% de las veces.

## ASR-30 Confidencialidad - Elevación de Privilegios:
> David

Como Medisupply, cuando un usuario autenticado intente ejecutar acciones fuera de su rol (p. ej. acceder a la sección administrativa), dado que el sistema está en operación normal, quiero que esta elevación de privilegios sea detectada en menos de 2 segundos y que la transacción sea cancelada inmediatamente, para prevenir la fuga de información sensible.

## ASR-31 Integridad - Tampering:
> Daniel

_Como_ Servicio de Inventario, cuando un usuario de bodega autenticado confirma el descargo de un pedido que incluye productos cuya bodega de origen no coincide con su bodega local, dado que el sistema opera normalmente y la consulta global de pedidos está permitida, _quiero_ rechazar la transacción de descargo _para_ preservar la integridad del inventario por bodega. Esto <u>debe ocurrir el 100% de las veces</u>.

## ASR-32 Integridad - Tampering/Spoofing:
> Daniel

_Como_ MediSupply (módulo de seguridad), cuando un usuario ya autenticado intenta editar un pedido o confirmar un descargo de inventario desde una ubicación geográfica no habitual en la misma sesión, dado que el sistema opera normalmente, _quiero_ rechazar la operación de escritura, marcar la sesión para verificación reforzada para mantener la integridad de los datos. <u>Esto debe ocurrir el 100% de las veces</u>.

## ASR-33 Integridad - Elevation:
> Daniel

_Como_ Servicio de Pedidos, cuando un usuario con rol Consulta que ya accedió (por exposición indebida de UI o enlace directo) a una pantalla de edición intenta crear/editar/cancelar un pedido, dado que el sistema opera normalmente, _quiero_ aceptar solo lectura y rechazar cualquier escritura para preservar la integridad de los pedidos aun ante la exposición. <u>Esto debe ocurrir el 100% de las veces</u>.

## ASR-34 Confidencialidad – Information Disclosure (Resistir):
> Nicolas

Como sistema MediSupply, cuando un usuario no autorizado intente acceder a reportes de pedidos con datos sensibles, dado que el sistema está operando normalmente, quiero enmascarar automáticamente toda la información sensible (ej. datos de clientes, cantidades, precios) para que solo los usuarios autorizados puedan verla, preservando la confidencialidad. Esto debe ocurrir el 100% de las veces.

## ASR-35 Confidencialidad – Spoofing (Reaccionar):
> Nicolas

Como sistema MediSupply, cuando un usuario autenticado intente acceder desde un dispositivo desconocido o sospechoso, dado que el sistema opera normalmente, quiero enviar un reto de verificación multifactor (MFA) y notificar al equipo de seguridad para reaccionar a un posible intento de suplantación, asegurando la confidencialidad de la información. Esto debe ocurrir el 100% de las veces.

## ASR-36 Confidencialidad – Elevación de Privilegios (Recuperarse):
> Nicolas

Como MediSupply, cuando se detecte que un usuario ha obtenido acceso indebido a datos confidenciales por una escalada de privilegios, dado que el sistema opera en un estado de incidente, quiero bloquear su sesión inmediatamente, revocar los tokens activos y restaurar la confidencialidad mediante un proceso de auditoría y recuperación de logs para garantizar trazabilidad. Esto debe suceder en menos de 5 minutos tras la detección.
