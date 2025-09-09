# ASR's Seguridad

## ASR-25 Integridad - Carolina: 

Como usuario autenticado cuando modifico datos críticos de órdenes o inventario dado que el sistema opera normalmente quiero que se registre automáticamente quién realizó la acción, qué cambió, cuándo y desde dónde para garantizar la integridad y trazabilidad de la información. Esto debe suceder el 100% de las veces.

## ASR-26 Integridad - Carolina: 

Como microservicio cuando envío un mensaje a otro servicio dado que el sistema opera normalmente quiero que se valide la integridad del mensaje mediante firma digital o checksum para asegurar que no ha sido alterado durante la transmisión. Esto debe suceder el 100% de las veces.

## ASR-27 Integridad - Carolina:

Como usuario autenticado cuando dos o más usuarios intentan modificar simultáneamente la misma orden dado que el sistema opera normalmente quiero que solo una transacción válida sea confirmada y las demás sean rechazadas para evitar inconsistencias. Esto debe suceder el 100% de las veces. 

## ASR-28 Confidencialidad - David: 

