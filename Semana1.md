# Architecturally Significant Requirements (ASR) - MediSupply: Optimización de la cadena de suministros médicos​

### * ASR-01 Disponibilidad: 
Como usuario institucional o comercial, cuando accedo a la plataforma desde cualquier país, dado que el sistema debe estar disponible 24/7 quiero poder ingresar a ella sin errores ni caídas para garantizar la continuidad del servicio esto debe suceder con una disponibilidad mensual del 99.95%

### * ASR-02 Seguridad: 
Como sistema debo denegar el acceso a usuarios no autorizados cuando intenten consultar pedidos sensibles, para generar una alerta automática, esto debe suceder en menos de 2 segundos.

### * ASR-03 Seguridad: 
Como usuario administrativo, quiero que el sistema requiera autenticación multifactor en accesos desde redes externas, para reducir el riesgo de intrusiones, esto debe suceder en un tiempo de validación ≤ 5s. (No esta implícita la medida pero estoy asumiendo algo estándar).

### * ASR-04 Disponibilidad: 
Como ingeniero de infraestructura cuando despliego una nueva versión, dado que el servicio no puede detenerse quiero realizar el despliegue sin cortes para garantizar continuidad esto debe suceder mediante zero-downtime deployment.

### * ASR-05 Disponibilidad: 
Como arquitecto de sistemas cuando defino el despliegue dado que se requieren múltiples zonas de disponibilidad quiero distribuir servicios críticos para asegurar resiliencia esto debe suceder con redundancia en al menos 2 zonas por región.

### * ASR-06 Disponibilidad: 
Como sistema cuando hay campañas sanitarias dado que la carga de pedidos aumenta quiero procesar hasta 400 pedidos por minuto, para mantener el rendimiento esto debe suceder con escalado automático horizontal.

### * ASR-07 Disponibilidad: 
Como usuario cuando accedo desde cualquier país o zona horaria dado que la plataforma debe operar 7x24x365 quiero un acceso seguro y continuo para garantizar cobertura regional esto debe suceder con autenticación y disponibilidad constante.

### * ASR-08 Seguridad: 
Como administrador del sistema cuando defino permisos de usuario dado que cada rol tiene responsabilidades diferentes quiero asignar y validar accesos por rol para proteger datos y funciones esto debe suceder con verificación en tiempo real.

### * ASR-09 Seguridad: 
Como sistema de seguridad cuando detecto accesos no permitidos o duplicación de pedidos dado que estas operaciones son críticas quiero generar una alerta automática para notificar al equipo de seguridad esto debe suceder en ≤ 2 segundos.

### * ASR-10 Seguridad: 
Como actor malicioso cuando intento ejecutar un ataque de inyección SQL o XSS dado que el sistema debe ser resiliente ante vulnerabilidades conocidas quiero que el sistema detecte y bloquee la amenaza para evitar compromisos de seguridad esto debe suceder con detección y bloqueo inmediato.

