En esta sección se presenta la documentación de los nuevos servicios RESTful desarrollados durante el Sprint 3, que extienden la API documentada en el Sprint 2 con los bounded contexts de Subscriptions e Internal Control, así como con los endpoints de streaming en tiempo real para presencia y lecturas de dispositivos.

**Base URL (Producción):** `https://www.api.cocina360.soulware.site`

**Base URL (Local):** `http://localhost:8080`

---

### Subscriptions API

Endpoints para la gestión del plan de suscripción y facturación de una organización, integrados con Stripe.

| Método | Endpoint | Descripción |
| ------ | -------- | ----------- |
| GET | `/organizations/{organizationId}/subscription` | Obtener la suscripción activa de una organización |
| POST | `/organizations/{organizationId}/subscription/plan` | Contratar o actualizar el plan de suscripción |
| POST | `/organizations/{organizationId}/subscription/downgrade` | Solicitar el downgrade del plan al finalizar el ciclo de facturación actual |
| POST | `/organizations/{organizationId}/subscription/resume` | Reanudar una suscripción marcada para downgrade o cancelación |
| GET | `/organizations/{organizationId}/subscription/invoices` | Listar las facturas emitidas a una organización |
| POST | `/stripe/webhooks` | Endpoint interno para la recepción de eventos de Stripe (pagos, facturas, cambios de suscripción) |

---

### Internal Control API — Control Processes

| Método | Endpoint | Descripción |
| ------ | -------- | ----------- |
| POST | `/organizations/{organizationId}/control-processes` | Crear un proceso de control interno |
| GET | `/organizations/{organizationId}/control-processes` | Listar los procesos de control de una organización |
| GET | `/control-processes/{id}` | Obtener un proceso de control por ID |
| PATCH | `/control-processes/{id}` | Actualizar nombre o estado de un proceso de control |

---

### Internal Control API — Control Formats

| Método | Endpoint | Descripción |
| ------ | -------- | ----------- |
| POST | `/control-processes/{processId}/formats` | Crear un formato de control dentro de un proceso |
| GET | `/control-processes/{processId}/formats` | Listar los formatos de control de un proceso |
| GET | `/formats/{id}` | Obtener un formato de control por ID |
| PUT | `/formats/{id}/fields` | Actualizar los campos de un formato de control |
| POST | `/formats/{id}/activate` | Activar un formato de control |
| POST | `/formats/{id}/suspend` | Suspender un formato de control |
| POST | `/formats/{id}/resume` | Reanudar un formato de control suspendido |
| POST | `/formats/{id}/cease` | Dar de baja definitiva a un formato de control |

---

### Internal Control API — Control Registries

| Método | Endpoint | Descripción |
| ------ | -------- | ----------- |
| POST | `/formats/{formatId}/registries` | Registrar un nuevo registro de control a partir de un formato |
| GET | `/formats/{formatId}/registries` | Listar los registros asociados a un formato de control |
| GET | `/registries/{id}` | Obtener un registro de control por ID |

---

### Security API — Device Presence & Live Readings

Endpoints para el monitoreo en tiempo real del estado de conexión y las lecturas de los dispositivos IoT de una organización.

| Método | Endpoint | Descripción |
| ------ | -------- | ----------- |
| GET | `/organizations/{organizationId}/devices/presence` | Obtener el estado de presencia (en línea/desconectado) de los dispositivos de una organización |
| GET | `/organizations/{organizationId}/devices/presence/stream` | Suscribirse (Server-Sent Events) a los cambios de presencia de los dispositivos en tiempo real |
| GET | `/organizations/{organizationId}/readings/stream` | Suscribirse (Server-Sent Events) a las lecturas de sensores IoT en tiempo real |
