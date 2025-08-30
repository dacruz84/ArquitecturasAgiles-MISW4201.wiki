## Estructura del ASR:

Como <**fuente**>, cuando <**estimulo**> dado que <**ambiente**> quiero <**descripción funcional**> para <**respuesta**>. Esto debe suceder <**medida de la respuesta**>


## Detección de las partes:

Fuente: Analista de logística
Estímulo: Ejecutar el cálculo de la ruta óptima de recolección de productos en bodega para abastecer una orden de compra
Ambiente: El sistema presentó falla en el cálculo de la ruta óptima
Artefacto: Componente de Voting
Descripción funcional: El componente de Voting detecte la falla
Respuesta: Enmascarar la falla dando la respuesta correcta
Medida de la respuesta: En menos de dos segundos

## Historia de arquitectura:

ASR-23: Detección de fallas cálculo de recomendación de abastecimiento

Como <**analista de logística**>, cuando <**ejecute el cálculo de la ruta óptima de recolección de productos en bodega para una orden de compra**> dado que <**el sistema presentó una falla**> en el cálculo de la misma, quiero que <**el componente de voting pueda detectarla**> para <**enmascararla dando la respuesta correcta**>. Esto debe suceder en <**menos de 2s**>