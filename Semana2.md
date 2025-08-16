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

### ASR-D01:
#### Disponibilidad del módulo de pedidos durante fallas de integración
Como representante comercial, cuando intento crear un pedido desde la aplicación móvil. Dado que las integraciones con sistemas regulatorios externos están temporalmente no disponibles yo quiero poder crear y registrar el pedido para que no se pierda la venta y pueda completar mi visita comercial. Esto debe suceder permitiendo el registro del pedido con validación diferida de normativas

### ASR-D02:
#### Disponibilidad durante mantenimientos programados
Como ingeniero de infraestructura, cuando necesito actualizar algoritmos de rutas logísticas. Dado que el sistema está en operación normal y se requiere zero-downtime deployment yo quiero realizar la actualización sin interrumpir el servicio para que las operaciones críticas de logística continúen funcionando. Esto debe suceder mediante despliegue gradual sin afectar la disponibilidad del sistema

### ASR-D03:
#### Disponibilidad durante actualización de inventarios masivos
Como sistema de inventarios, cuando se ejecutan actualizaciones masivas de productos (carga de catálogos externos). Dado que el sistema está en operación normal y se requiere procesar hasta 5,500 referencias de productos yo quiero mantener la disponibilidad de consultas de inventario para que los comerciales puedan seguir consultando disponibilidad mientras se actualizan los catálogos. Esto debe suceder manteniendo disponibilidad del módulo de consultas durante todo el proceso de carga masiva