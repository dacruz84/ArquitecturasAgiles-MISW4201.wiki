# Backlog ASR

### ASR-01 Disponibilidad: 
Como usuario institucional o comercial, cuando accedo a la plataforma desde cualquier país, dado que el sistema debe estar disponible 24/7 en condiciones normales de operación, quiero poder ingresar y utilizar la plataforma sin errores ni caídas, para garantizar la continuidad del servicio, esto debe suceder con una disponibilidad mensual mínima del 99.95%, sin contar ventanas de mantenimiento.

### ASR-02 Seguridad: 
Como sistema, cuando un usuario no autorizado intente consultar pedidos sensibles, dado que la consulta se realiza a través de la plataforma en un entorno de producción con autenticación y autorización activas y el sistema está operando en condiciones normales, quiero denegar la solicitud de acceso, para prevenir el acceso no autorizado a información sensible, esto debe suceder registrando el evento en el sistema de auditoría y generando automáticamente una alerta de seguridad.

### ASR-03 Latencia
Como sistema, cuando se detecta un acceso no autorizado, dado que el sistema está operando en condiciones normales, quiero generar la alerta de seguridad, para que el equipo de seguridad reaccione rápidamente, esto debe suceder en un tiempo máximo de 2 segundos.

### ASR-03 Seguridad: 
Como usuario administrativo, cuando inicio sesión desde una red externa, dado que el sistema está operando en condiciones normales y requiere control de acceso estricto, quiero que se solicite autenticación multifactor, para reducir el riesgo de intrusiones, esto debe suceder con validación correcta de los factores y registro de la actividad.

### ASR-04 Latencia:
Como usuario administrativo, cuando inicio sesión desde una red externa, dado que el sistema está operando en condiciones normales, quiero completar el proceso de autenticación multifactor, para acceder a mis funciones autorizadas sin demoras innecesarias, esto debe suceder en un tiempo máximo de 5 segundos.

### ASR-05 Disponibilidad: 
Como ingeniero de infraestructura, cuando despliego una nueva versión, dado que el sistema está en operación normal y se realiza un mantenimiento planificado, quiero realizar el despliegue sin cortes, para garantizar la continuidad del servicio, esto debe suceder mediante un proceso de zero-downtime deployment.

### ASR-06 Disponibilidad: 
Como arquitecto de sistemas, cuando defino el despliegue, dado que el sistema está en operación normal y requiere alta disponibilidad en múltiples zonas geográficas, quiero distribuir los servicios críticos, para asegurar la resiliencia ante fallos, esto debe suceder con redundancia en al menos dos zonas de disponibilidad por región.

### ASR-07 Escalabilidad: 
Como sistema, cuando se produce una campaña sanitaria que aumenta la carga de pedidos, dado que el sistema está operando en condiciones de alta demanda con picos temporales de carga, quiero procesar hasta 400 pedidos por minuto, para mantener el rendimiento durante el evento, esto debe suceder mediante escalado automático horizontal.

### ASR-08 Seguridad: 
Como usuario, cuando accedo a la plataforma desde cualquier país o zona horaria, dado que el sistema está en operación normal y requiere autenticación para garantizar acceso seguro, quiero autenticarme correctamente antes de poder acceder a las funcionalidades, para garantizar que solo usuarios autorizados utilicen el sistema, esto debe suceder con mecanismos de autenticación activos en todos los accesos.

### ASR-09 Seguridad: 
Como administrador del sistema, cuando defino permisos de usuario, dado que el sistema está en operación normal y los usuarios autenticados ya han accedido a la plataforma, quiero asignar y validar accesos por rol, para proteger datos y funciones, esto debe suceder con verificación en tiempo real y registro de cambios.

### ASR-10 Seguridad: 
Como sistema de seguridad, cuando detecto accesos no permitidos o duplicación de pedidos, dado que el sistema está en operación normal y estas operaciones son críticas, quiero generar una alerta automática, para notificar al equipo de seguridad, esto debe suceder registrando la alerta en el sistema de monitoreo.

### ASR-11 Latencia: 
Como sistema de seguridad, cuando detecto accesos no permitidos o duplicación de pedidos, dado que el sistema está en operación normal, quiero generar la alerta automática, para que el equipo de seguridad reaccione a tiempo, esto debe suceder en ≤ 2 segundos.

### ASR-12 Seguridad: 
Como actor malicioso, cuando intento ejecutar un ataque de inyección SQL o XSS, dado que el sistema está en operación normal y debe ser resiliente ante vulnerabilidades conocidas, quiero que el sistema detecte y bloquee la amenaza, para evitar compromisos de seguridad, esto debe suceder con detección y bloqueo inmediato y registro en auditoría.

***

# ASRs de Disponibilidad

### ASR-13:
#### Recuperación automática tras despliegue fallido
Como pipeline de despliegue continuo, quiero revertir automáticamente a la versión estable anterior para recuperar el servicio, dado que se detecta error crítico tras un despliegue en operación no normal, se medirá por una recuperación total en menos de 5 minutos.

Enunciado: “La plataforma debe garantizar la disponibilidad del servicio durante actualizaciones y cambios, evitando interrupciones en la operación y permitiendo recuperación rápida en caso de fallas.”

### ASR-14:
#### Reenvío de mensajes ante caída de nodo de mensajería
Como componente de orquestación de pedidos, cuando envío un mensaje de confirmación y detecto que el nodo de mensajería principal está caído,
dado que el sistema está en un estado parcial de servicio por fallo en la cola principal, quiero reenviar el mensaje a un nodo secundario disponible,
para no interrumpir el flujo de confirmaciones, esto debe suceder sin pérdida de mensajes y con un retraso máximo de 5 segundos.

Enunciado: “El sistema debe manejar integraciones y orquestación de pedidos en tiempo real, asegurando que la mensajería entre componentes sea confiable y sin pérdida de información, incluso en caso de fallos en nodos individuales.”

### ASR-15:
#### Aislamiento de datos corruptos para mantener consultas operativas
Como sistema de inventarios, cuando detecto que un lote de registros está corrupto o inconsistente en la base de datos, dado que el sistema se encuentra en un estado de recuperación de datos, quiero aislar los registros afectados y seguir sirviendo las consultas con el resto de la información íntegra,
para mantener la disponibilidad del módulo de consultas, esto debe suceder aplicando reglas de degradación y registro de incidencia en menos de 5 segundos.

Enunciado: “La plataforma debe asegurar la disponibilidad de la información de inventarios y productos, manteniendo la integridad y confiabilidad de los datos para los usuarios, aun cuando se presenten problemas en los registros.”

### ASR-16:
#### Disponibilidad del módulo de pedidos durante fallas de integración
Como representante comercial, cuando intento crear un pedido desde la aplicación móvil, dado que las integraciones con sistemas regulatorios externos pueden estar temporalmente no disponibles o la validación de normativas tarde demasiado, quiero poder crear y registrar el pedido como borrador con estado pendiente de validación, para no perder la venta y poder completar mi visita comercial, esto debe suceder permitiendo el registro inmediato del pedido con los datos mínimos, dejando la validación como proceso diferido a completarse en un tiempo ≤ 5 minutos.

### ASR-17:
#### Disponibilidad durante mantenimientos programados
Como ingeniero de infraestructura, cuando necesito actualizar algoritmos de rutas logísticas. Dado que el sistema está en operación normal y se requiere zero-downtime deployment yo quiero realizar la actualización sin interrumpir el servicio para que las operaciones críticas de logística continúen funcionando. Esto debe suceder mediante despliegue gradual sin afectar la disponibilidad del sistema (100% durante la actualización).

### ASR-18:
#### Disponibilidad durante actualización de inventarios masivos
Como sistema de inventarios, cuando se ejecutan actualizaciones masivas de productos (carga de catálogos externos). Dado que el sistema está en operación normal y se requiere procesar hasta 5,500 referencias de productos yo quiero mantener la disponibilidad de consultas de inventario para que los comerciales puedan seguir consultando disponibilidad mientras se actualizan los catálogos. Esto debe suceder manteniendo la disponibilidad del módulo de consultas durante todo el proceso de carga masiva y el tiempo de respuesta de cada consulta ≤ 2 segundos.

### ASR-19:
#### Reintento controlado en pagos fallidos
Como módulo de pagos, cuando una solicitud al Gateway tarde más de 3 s o devuelva un error transitorio, dado que el sistema está en estado de error temporal de conexión, quiero realizar un único reintento inmediato para dar oportunidad de completar la transacción, para mantener disponible el flujo de checkout sin obligar al usuario a reiniciar todo el proceso, esto debe suceder dejando el pago en estado pendiente si el reintento también falla. Al menos el 95% de los pagos deben estar registrados correctamente en ≤ 5 s durante estados de error temporal.

### ASR-20: 
#### token anti-duplicado (idempotencia)
Como integración del sistema con módulo de pagos externos, cuando varios usuarios envíen multiples solicitudes de pago por reintentos manuales o fallos de conectividad, dado que el sistema está en estado de alta concurrencia por compras paralelas masivas, quiero usar un token de idempotencia por transacción, para asegurar que solo se procese un cobro único y mantener disponible el flujo de integración de pago. Esto debe suceder guardando el resultado de la primera operación válida y devolviéndolo en solicitudes posteriores con el mismo token; el tiempo de validación del token debe ser ≤ 2 segundos.

### ASR-21: 
#### Disponibilidad de notificaciones de pedido con bandeja in-app
Como módulo de notificaciones, cuando se confirma un pedido, dado que en producción el proveedor externo de mensajería puede estar temporalmente indisponible, quiero guardar la notificación en una bandeja interna y mostrar un aviso en pantalla para asegurar que el usuario la reciba aun con la indisponibilidad externa. Esto debe suceder garantizando una entrega efectiva del 100% de los mensajes de notificación por intento, considerándose “entregado” si hay acuse del proveedor externo o si queda persistido en la bandeja in-app y se muestra en el siguiente inicio de sesión.

### ASR-22
#### Detección de fallas optimización de compras
Como componente de Compras, cuando ocurra un error en el cálculo de optimización de compras y el sistema este degradado por dicha falla, quiero que se este sea detectado en menos 300 ms para registrarlo. Esto debe suceder el 100% de las veces.

### ASR-23
#### Detección de fallas calculo de recomendación de abastecimiento
Como componente de Logística, cuando ocurra un error en el cálculo de recomendación de abastecimiento de pedido y el sistema este degradado por dicha falla, quiero que este sea detectado en menos 300 ms para registrarlo. Esto debe suceder el 100% de las veces.

### ASR-24 
#### Detección de fallas algoritmo de recomendación de productos complementarios
Como componente de Ventas, cuando ocurra un error en la ejecución del algoritmo de recomendaciones de productos complementarios o alternativos y el sistema este degradado por dicha falla, quiero que se este sea detectado en menos 300 ms para registrarlo. Esto debe suceder el 100% de las veces.