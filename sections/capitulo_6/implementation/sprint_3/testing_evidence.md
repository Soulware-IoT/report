Para la verificación de las funcionalidades desarrolladas en este sprint, el equipo continuó con el enfoque **Behavior-Driven Development (BDD)** utilizando el lenguaje **Gherkin** para especificar el comportamiento esperado, respaldado por la suite de pruebas unitarias en **JUnit 5** y **Mockito** ejecutada sobre el backend. Las pruebas se concentraron en las funcionalidades de mayor riesgo del sprint: la jerarquía de permisos de organización, el registro de presencia en tiempo real de los dispositivos IoT/Edge y la distribución de lecturas en vivo mediante Server-Sent Events (SSE).

**Resultados de ejecución (`./mvnw test`, repositorio `backend`)**

| Test Class | Tests Run | Failures | Errors | Skipped |
| ---------- | --------- | -------- | ------ | ------- |
| AccessLevelTest | 9 | 0 | 0 | 0 |
| AuthorizationApiImplTest | 5 | 0 | 0 | 0 |
| OrganizationMemberCommandServiceTest | 3 | 0 | 0 | 0 |
| OrganizationMemberPermissionsTest | 6 | 0 | 0 | 0 |
| PermissionLevelTest | 10 | 0 | 0 | 0 |
| DevicePresenceRegistryTest | 5 | 0 | 0 | 0 |
| ReadingPresenceListenerTest | 2 | 0 | 0 | 0 |
| ReadingSseRegistryTest | 4 | 0 | 0 | 0 |
| OrganizationSseHubTest | 4 | 0 | 0 | 0 |
| **Total** | **48** | **0** | **0** | **0** |

---

**Jerarquía de permisos al asignar roles dentro de una organización**

```gherkin
Feature: Asignación de niveles de permiso en una organización

  Background:
    Given una organización con miembros en distintos niveles de permiso (None, Member, Lieutenant, Admin)

  Scenario: Un Admin puede asignar el nivel Lieutenant a otro miembro
    Given el solicitante tiene nivel Admin en la organización
    When solicita asignar el nivel Lieutenant a otro miembro
    Then la asignación se persiste correctamente

  Scenario: Un Lieutenant no puede asignar el nivel Lieutenant a otro miembro
    Given el solicitante tiene nivel Lieutenant en la organización
    When solicita asignar el nivel Lieutenant a otro miembro
    Then la solicitud es rechazada
    And no se persiste ningún cambio

  Scenario: Un usuario que no pertenece a la organización no puede modificar permisos
    Given el solicitante no es miembro de la organización
    When solicita modificar el permiso de un miembro
    Then el sistema responde con Forbidden
```

---

**Presencia en tiempo real de dispositivos IoT y Edge**

```gherkin
Feature: Registro de presencia de dispositivos

  Scenario: Primer contacto de un dispositivo transmite el evento "online"
    Given un dispositivo IoT no registrado previamente en el registro de presencia
    When el dispositivo envía su primera señal (touch)
    Then el sistema difunde un evento de presencia "online" para ese dispositivo

  Scenario: Contactos repetidos mientras el dispositivo está en línea no generan ruido
    Given un dispositivo ya marcado como "online"
    When el dispositivo envía señales adicionales dentro de la ventana de vida
    Then el sistema no vuelve a difundir el evento "online"

  Scenario: Un dispositivo inactivo pasa a "offline" exactamente una vez
    Given un dispositivo cuya última señal excede la ventana de vida configurada
    When el barrido periódico (sweep) se ejecuta
    Then el sistema marca al dispositivo como "offline"
    And no vuelve a emitir el evento "offline" en barridos subsecuentes

  Scenario: Un dispositivo puede volver a estar "online" tras marcarse "offline"
    Given un dispositivo previamente marcado como "offline"
    When el dispositivo vuelve a enviar una señal
    Then el sistema difunde nuevamente el evento "online"

  Scenario: El snapshot de presencia está limitado a la organización solicitante
    Given dispositivos de presencia registrados en distintas organizaciones
    When se solicita el snapshot de presencia de una organización específica
    Then solo se incluyen los dispositivos que pertenecen a esa organización
```

---

**Distribución de lecturas en vivo vía Server-Sent Events**

```gherkin
Feature: Streaming de lecturas IoT en tiempo real

  Scenario: Una lectura solo llega a los suscriptores de su organización
    Given suscriptores conectados a distintas organizaciones
    When se transmite una lectura para una organización específica
    Then únicamente los suscriptores de esa organización reciben el evento

  Scenario: Transmitir a una organización sin suscriptores no produce efecto
    Given una organización sin suscriptores conectados
    When se transmite una lectura para esa organización
    Then la operación no produce ningún efecto ni error

  Scenario: Un suscriptor caído se remueve sin bloquear al resto
    Given múltiples suscriptores conectados a la misma organización, uno de ellos con la conexión caída
    When se transmite una nueva lectura
    Then el suscriptor caído es removido del registro
    And el resto de suscriptores reciben la lectura sin interrupciones

  Scenario: El heartbeat detecta clientes caídos en todas las organizaciones
    Given suscriptores activos e inactivos distribuidos en varias organizaciones
    When se ejecuta el heartbeat periódico
    Then se alcanza a todas las organizaciones con suscriptores
    And los clientes caídos son detectados y removidos
```
