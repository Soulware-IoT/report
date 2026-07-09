En este Sprint 3, se cerró el ciclo de negocio de Cocina360: se completó la gestión de suscripciones y facturación, el módulo de Internal Control, el monitoreo de dispositivos IoT en tiempo real y la integración de punta a punta del actuador contra incendios, además de consolidar el despliegue de todos los servicios en producción.

**Backend**

Se completaron los bounded contexts de Subscriptions (integración con Stripe para planes, facturación y webhooks de pago) e Internal Control (procesos, formatos y registros), además de los endpoints de streaming en tiempo real (Server-Sent Events) para presencia y lecturas de dispositivos.

+ **Evidencia:**

<img src="../../../../img/capitulo_6/sprint_3/execution_evidence/backend_api_1.png">

**API Gateway**

Se extendió el enrutamiento del API Gateway para exponer los nuevos endpoints de facturación, invoices y telemetría en tiempo real hacia los clientes web y mobile.

**Aplicación Web**

Se implementaron las interfaces de Internal Control (procesos, formatos, registros), la gestión completa de organizaciones (miembros, invitaciones, edición) y la integración de facturación con Stripe, permitiendo a los administradores operar la organización de principio a fin desde la web.

+ **Evidencia:**

<img src="../../../../img/capitulo_6/sprint_3/execution_evidence/web_organizations_1.png">

**Aplicación Mobile**

Se incorporaron los procesos de control interno, la gestión de organizaciones y suscripciones, el registro/administración de dispositivos edge, y la visualización de lecturas de sensores en tiempo real mediante SSE.

+ **Evidencia:**

<img src="../../../../img/capitulo_6/sprint_3/execution_evidence/mobile1.png" style="max-height: 400px;">

**Sistema Embebido (IoT Device) y Actuador**

Se integró el actuador (servo) de respuesta contra incendios, cerrando el lazo de control físico: una lectura crítica captada por el dispositivo se propaga a través del edge gateway y el broker MQTT hasta activar el actuador de forma automática, con soporte también para activación manual.

**Aplicación Edge y Edge Gateway**

Se completó la integración de los dispositivos edge con el broker MQTT para el reenvío de comandos de activación del actuador, además de ajustes de configuración para su despliegue en producción.

**Landing Page**

Se finalizó la identidad visual (paleta de colores, iconografía), se agregaron las secciones "Sobre el equipo" y "Sobre el producto", y se enlazaron los CTAs hacia la web application desplegada y hacia la distribución de la aplicación mobile vía Firebase App Distribution.

+ **Evidencia:**

<img src="../../../../img/capitulo_6/sprint_3/execution_evidence/landing_1.png">
