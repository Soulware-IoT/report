**Aplicación a evaluar: Cocina360 – Plataforma de Gestión de Controles Internos y Seguridad IoT para Restaurantes**

**TAREAS EVALUADAS**

Las tareas incluidas en la evaluación fueron:

1. Inicio de sesión / incorporación al restaurante mediante invitación
2. Interpretación del estado general de seguridad de la cocina (verde/rojo)
3. Navegación y comprensión de las pantallas principales
4. Revisión de alertas y eventos de seguridad
5. Registro y llenado de controles internos (formularios/checklists)
6. Solicitud de ayuda ante una emergencia

**TABLA DE ESCALA DE SEVERIDAD**

| Nivel | Descripción |
|---|---|
| **1** | Problema superficial: puede ser superado fácilmente o ocurre con poca frecuencia. No necesita ser arreglado salvo que haya tiempo disponible. |
| **2** | Problema menor: ocurre más frecuentemente o es algo más difícil para el usuario. Recomendado arreglarlo en un siguiente release con baja prioridad. |
| **3** | Problema mayor: ocurre frecuentemente o el usuario no puede resolverlo. Se debe corregir con prioridad alta. |
| **4** | Problema muy grave: impide al usuario continuar. Debe corregirse antes del lanzamiento. |

**TABLA RESUMEN DE PROBLEMAS**

| # | Problema identificado | Severidad | Heurística / Principio violado |
|---|---|---|---|
| 1 | La plataforma solo notifica el estado de los dispositivos, pero no permite que el sistema tome el control del restaurante (ej. cortar el gas o la energía automáticamente ante una alerta crítica) | 3 | Information Architecture – Is it complete? |
| 2 | No existe una opción para exportar o imprimir los controles internos completados | 2 | Information Architecture – Is it complete? |

**DESCRIPCIÓN DETALLADA DE PROBLEMAS**

### Problema #1 – Sin control automático del restaurante ante alertas críticas

**Severidad:** 3

**Heurística violada:** Information Architecture – Is it complete?

**Problema:** Los entrevistados señalaron que, ante una alerta crítica (por ejemplo, una fuga de gas), esperarían que la plataforma pudiera actuar directamente sobre el restaurante (cortar el suministro, apagar un equipo) y no solo mostrar la notificación, dejando toda la respuesta en manos del personal.

**Recomendación:** Evaluar como funcionalidad futura la integración con actuadores IoT que permitan ejecutar acciones automáticas o semiautomáticas (con confirmación del usuario) ante alertas críticas predefinidas.

---

### Problema #2 – Sin exportación o impresión de controles internos

**Severidad:** 2

**Heurística violada:** Information Architecture – Is it complete?

**Problema:** Los entrevistados indicaron que necesitan poder exportar o imprimir los controles internos completados, ya sea para respaldo físico, auditorías externas o exigencias sanitarias, funcionalidad que actualmente no existe en la plataforma.

**Recomendación:** Incorporar una opción de exportación a PDF/Excel y una vista de impresión para los controles internos, individuales o por rango de fechas.
