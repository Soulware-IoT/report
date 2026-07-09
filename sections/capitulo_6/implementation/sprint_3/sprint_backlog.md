En este sprint se cierra el ciclo de negocio de Cocina360: se completan los módulos de Internal Control y Suscripciones/Facturación, se habilita el monitoreo en tiempo real de dispositivos IoT, se integra el actuador contra incendios de punta a punta y se consolida el despliegue de todos los servicios en producción. La totalidad de las historias comprometidas fue completada, dado que corresponde al sprint de cierre del proyecto.

<table>
    <thead>
        <tr>
            <th colspan="2">User Story</th>
            <th colspan="6">Work-Item / Task</th>
        </tr>
        <tr>
            <th><strong>Id</strong></th>
            <th><strong>Title</strong></th>
            <th><strong>Id</strong></th>
            <th><strong>Title</strong></th>
            <th><strong>Description</strong></th>
            <th><strong>Estimation (Hours)</strong></th>
            <th><strong>Assigned To</strong></th>
            <th><strong>Status</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2">US-41</td>
            <td rowspan="2">Contratar plan de suscripción de la organización</td>
            <td>T41</td>
            <td>Diseño de selección de plan</td>
            <td>Diseñar la pantalla de selección y confirmación del plan de suscripción</td>
            <td>4</td>
            <td>Chi Cruzatt</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T42</td>
            <td>Integración de checkout con Stripe</td>
            <td>Desarrollar el endpoint y la integración con Stripe para contratar y actualizar el plan</td>
            <td>7</td>
            <td>Orozco Torres</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-42</td>
            <td rowspan="2">Visualizar facturas de la organización</td>
            <td>T43</td>
            <td>API de listado de facturas</td>
            <td>Implementar endpoint GET para recuperar las facturas emitidas a una organización</td>
            <td>3</td>
            <td>Álvaro Joaquín</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T44</td>
            <td>Vista de historial de facturación</td>
            <td>Desarrollar la pantalla web y móvil para visualizar el historial de facturas</td>
            <td>5</td>
            <td>Guerrero Tomas</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-43</td>
            <td rowspan="2">Procesar eventos de pago mediante webhooks de Stripe</td>
            <td>T45</td>
            <td>Endpoint de recepción de webhooks</td>
            <td>Implementar el endpoint que recibe y valida los eventos enviados por Stripe</td>
            <td>5</td>
            <td>Orozco Torres</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T46</td>
            <td>Sincronización de estado de suscripción</td>
            <td>Actualizar el estado de la suscripción de la organización según el evento recibido</td>
            <td>6</td>
            <td>Kevin Jorge</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-44</td>
            <td rowspan="2">Reanudar o cancelar una suscripción</td>
            <td>T47</td>
            <td>Diseño de cancelación y reanudación</td>
            <td>Diseñar el flujo de downgrade, cancelación y reanudación de una suscripción</td>
            <td>3</td>
            <td>León Vivas</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T48</td>
            <td>Implementación de downgrade/resume</td>
            <td>Desarrollar la lógica de negocio para el downgrade y la reanudación de la suscripción</td>
            <td>5</td>
            <td>Henry Paolo</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-45</td>
            <td rowspan="2">Monitorear presencia de dispositivos IoT en tiempo real</td>
            <td>T49</td>
            <td>Registro de presencia de dispositivos</td>
            <td>Implementar el registro que marca dispositivos como online/offline según su última señal</td>
            <td>6</td>
            <td>Orozco Torres</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T50</td>
            <td>Endpoint y stream de presencia</td>
            <td>Exponer el snapshot y el canal SSE de presencia por organización</td>
            <td>5</td>
            <td>Fabrizio Amir</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-46</td>
            <td rowspan="2">Visualizar lecturas de sensores en tiempo real</td>
            <td>T51</td>
            <td>Canal SSE de lecturas</td>
            <td>Desarrollar el registro y la difusión de lecturas por organización vía Server-Sent Events</td>
            <td>7</td>
            <td>Nelson Fabrizio</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T52</td>
            <td>Dashboard de lecturas en vivo</td>
            <td>Consumir el stream de lecturas en la aplicación web y móvil con gráficos en tiempo real</td>
            <td>8</td>
            <td>Chi Cruzatt</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-47</td>
            <td rowspan="2">Activación del actuador contra incendios</td>
            <td>T53</td>
            <td>Integración del servo en el dispositivo embebido</td>
            <td>Implementar el control del servo y su conexión MQTT en el firmware del dispositivo</td>
            <td>8</td>
            <td>Kevin Jorge</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T54</td>
            <td>Comando de activación desde el backend</td>
            <td>Desarrollar el flujo backend → edge gateway → broker MQTT → dispositivo para activar el actuador</td>
            <td>8</td>
            <td>Guerrero Tomas</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-48</td>
            <td rowspan="2">Gestionar procesos de control interno</td>
            <td>T55</td>
            <td>API de procesos de control</td>
            <td>Implementar la creación, listado y actualización de procesos de control por organización</td>
            <td>5</td>
            <td>Álvaro Joaquín</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T56</td>
            <td>Vista de gestión de procesos</td>
            <td>Desarrollar la interfaz web para crear y administrar procesos de control</td>
            <td>4</td>
            <td>León Vivas</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-49</td>
            <td rowspan="2">Gestionar el ciclo de vida de formatos de control</td>
            <td>T57</td>
            <td>Endpoints de ciclo de vida de formatos</td>
            <td>Implementar activación, suspensión, reanudación y baja de formatos de control</td>
            <td>6</td>
            <td>Henry Paolo</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T58</td>
            <td>Editor de campos de formato</td>
            <td>Desarrollar la interfaz para editar los campos de un formato de control existente</td>
            <td>5</td>
            <td>Fabrizio Amir</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-50</td>
            <td rowspan="2">Registrar y consultar registros de un formato de control</td>
            <td>T59</td>
            <td>API de registros de control</td>
            <td>Implementar la creación y consulta de registros asociados a un formato de control</td>
            <td>5</td>
            <td>Nelson Fabrizio</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T60</td>
            <td>Formulario móvil de registro</td>
            <td>Desarrollar el formulario dinámico de captura de registros desde la app móvil</td>
            <td>6</td>
            <td>Guerrero Tomas</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-51</td>
            <td rowspan="2">Redirigir desde la landing page hacia la web app y distribuir la app mobile</td>
            <td>T61</td>
            <td>Enlaces de despliegue en la landing</td>
            <td>Actualizar los CTAs de la landing para enlazar con la web application desplegada</td>
            <td>2</td>
            <td>Kevin Jorge</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T62</td>
            <td>CTA de distribución de la app mobile</td>
            <td>Integrar el enlace de Firebase App Distribution en la landing page</td>
            <td>2</td>
            <td>Chi Cruzatt</td>
            <td>Done</td>
        </tr>
        <tr>
            <td rowspan="2">US-52</td>
            <td rowspan="2">Consolidar el despliegue de todos los servicios en Render</td>
            <td>T63</td>
            <td>Migración de backend y api-gw a Render</td>
            <td>Migrar los servicios previamente desplegados en Railway hacia Render con dominios propios</td>
            <td>5</td>
            <td>Orozco Torres</td>
            <td>Done</td>
        </tr>
        <tr>
            <td>T64</td>
            <td>Despliegue de landing, web app y edge gateway</td>
            <td>Configurar y verificar el despliegue en Render de la landing, la web application y el edge gateway</td>
            <td>4</td>
            <td>León Vivas</td>
            <td>Done</td>
        </tr>
    </tbody>
</table>
