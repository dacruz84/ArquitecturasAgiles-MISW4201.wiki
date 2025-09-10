# ASR's Seguridad

Recuerden el modelo:

Como <**fuente**>, cuando <**estímulo**> dado que <**ambiente**>, quiero <**descripción funcional**> para <**respuesta**>. Esto debe suceder <**medida de a respuesta**>

## ASR-25 Integridad - Tampering - Carolina: 

Como usuario autenticado, cuando modifico datos críticos de órdenes o inventario, dado que el sistema opera normalmente, quiero que se registre automáticamente quién realizó la acción, qué cambió, cuándo y desde dónde para garantizar la integridad y trazabilidad de la información. Esto debe suceder el 100% de las veces.

## ASR-26 Integridad - Repudiation - Carolina: 

Como microservicio, cuando envío un mensaje a otro servicio, dado que el sistema opera normalmente, quiero que se valide la integridad del mensaje mediante firma digital o checksum para asegurar que no ha sido alterado durante la transmisión. Esto debe suceder el 100% de las veces.

## ASR-27 Integridad - Denial of Service (DoS) - Carolina:

Como usuario autenticado, cuando dos o más usuarios intentan modificar simultáneamente la misma orden, dado que el sistema opera normalmente, quiero que solo una transacción válida sea confirmada y las demás sean rechazadas para evitar inconsistencias. Esto debe suceder el 100% de las veces. 

## ASR-28 Confidencialidad - Suplantación - David: 
Como cliente institucional, cuando envío la información de un pedido dado que el sistema opera con normalidad, quiero que solo las personas autorizadas puedan ver el contenido para conservar su privacidad. Esto debe ocurrir el 100% de las veces.

## ASR-29 Confidencialidad - Suplantación - David: 
Como MediSupply, cuando almaceno la información de los pedidos de un cliente institucional, quiero que solo las personas autorizadas puedan ver su contenido para respetar la privacidad del cliente. Esto debe ocurrir el 100% de las veces.

## ASR-30 Confidencialidad - Elevación de Privilegios - David:
Como Medisupply, cuando un usuario autenticado intente acceder a la sección administrativa, dado que el sistema se encuentra en operación normal, quiero que el mismo valide su autorización basada en roles para que solo pueda acceder a las operaciones propias de su rol. Esto debe ocurrir el 100% de las veces.




