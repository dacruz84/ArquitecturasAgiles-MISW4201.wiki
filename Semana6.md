# ASR's Seguridad

Recuerden el modelo:

Como <**fuente**>, cuando <**estímulo**> dado que <**ambiente**>, quiero <**descripción funcional**> para <**respuesta**>. Esto debe suceder <**medida de a respuesta**>

## ASR-25 Integridad - Tampering:
> Carolina

Como usuario autenticado, cuando modifico datos críticos de órdenes o inventario, dado que el sistema opera normalmente, quiero que se registre automáticamente quién realizó la acción, qué cambió, cuándo y desde dónde para garantizar la integridad y trazabilidad de la información. Esto debe suceder el 100% de las veces.

## ASR-26 Integridad - Repudiation:
> Carolina 

Como microservicio, cuando envío un mensaje a otro servicio, dado que el sistema opera normalmente, quiero que se valide la integridad del mensaje mediante firma digital o checksum para asegurar que no ha sido alterado durante la transmisión. Esto debe suceder el 100% de las veces.

## ASR-27 Integridad - Denial of Service (DoS):
> Carolina

Como usuario autenticado, cuando dos o más usuarios intentan modificar simultáneamente la misma orden, dado que el sistema opera normalmente, quiero que solo una transacción válida sea confirmada y las demás sean rechazadas para evitar inconsistencias. Esto debe suceder el 100% de las veces. 

## ASR-28 Confidencialidad - Suplantación:
> David 

Como cliente institucional, cuando envío la información de un pedido dado que el sistema opera con normalidad, quiero que solo las personas autorizadas puedan ver el contenido para conservar su privacidad. Esto debe ocurrir el 100% de las veces.

## ASR-29 Confidencialidad - Suplantación: 
> David

Como MediSupply, cuando almaceno la información de los pedidos de un cliente institucional, quiero que solo las personas autorizadas puedan ver su contenido para respetar la privacidad del cliente. Esto debe ocurrir el 100% de las veces.

## ASR-30 Confidencialidad - Elevación de Privilegios:
> David

Como Medisupply, cuando un usuario autenticado intente acceder a la sección administrativa, dado que el sistema se encuentra en operación normal, quiero que el mismo valide su autorización basada en roles para que solo pueda acceder a las operaciones propias de su rol. Esto debe ocurrir el 100% de las veces.

## ASR-31 Integridad - Tampering:
> Daniel

_Como_ usuario autenticado, cuando consulto inventario, dado que el sistema opera normalmente, _quiero_ ver únicamente los productos y cantidades de mi bodega activa _para_ proteger la confidencialidad y consistencia del inventario. Esto <u>debe ocurrir el 100% de las veces</u>.

## ASR-32 Integridad - Spoofing:
> Daniel

_Como_ MediSupply (módulo de seguridad), cuando un usuario inicia sesión desde una ubicación no habitual, dado que el sistema opera normalmente, _quiero_ solicitar verificación adicional y habilitar solo módulos no sensibles hasta completar la verificación, _para_ mantener la integridad y confidencialidad. <u>Esto debe ocurrir el 100% de las veces</u>.

## ASR-33 Integridad - Elevation:
> Daniel

_Como_ usuario con rol Consulta, cuando accedo al módulo de pedidos, dado que el sistema opera normalmente, _quiero_ tener acceso solo a lectura (ver y exportar) _para_ preservar la integridad de los pedidos. <u>Esto debe ocurrir el 100% de las veces</u>.

## ASR-34 Confidencialidad – Information Disclosure (Resistir):
> Nicolas

Como sistema MediSupply, cuando un usuario no autorizado intente acceder a reportes de pedidos con datos sensibles, dado que el sistema está operando normalmente, quiero enmascarar automáticamente toda la información sensible (ej. datos de clientes, cantidades, precios) para que solo los usuarios autorizados puedan verla, preservando la confidencialidad. Esto debe ocurrir el 100% de las veces.

## ASR-35 Confidencialidad – Spoofing (Reaccionar):
> Nicolas

Como sistema MediSupply, cuando un usuario autenticado intente acceder desde un dispositivo desconocido o sospechoso, dado que el sistema opera normalmente, quiero enviar un reto de verificación multifactor (MFA) y notificar al equipo de seguridad para reaccionar a un posible intento de suplantación, asegurando la confidencialidad de la información. Esto debe ocurrir el 100% de las veces.

## ASR-36 Confidencialidad – Elevación de Privilegios (Recuperarse):
> Nicolas

Como MediSupply, cuando se detecte que un usuario ha obtenido acceso indebido a datos confidenciales por una escalada de privilegios, dado que el sistema opera en un estado de incidente, quiero bloquear su sesión inmediatamente, revocar los tokens activos y restaurar la confidencialidad mediante un proceso de auditoría y recuperación de logs para garantizar trazabilidad. Esto debe suceder en menos de 5 minutos tras la detección.
