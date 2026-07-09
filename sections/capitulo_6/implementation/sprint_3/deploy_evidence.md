En esta sección se presenta la evidencia del despliegue de los servicios desarrollados durante el Sprint 3. Como parte del cierre del proyecto, toda la infraestructura fue consolidada en **Render**, migrando desde la combinación previa de Vercel, Azure y Railway utilizada en sprints anteriores.

**Landing Page**

La landing page fue redesplegada en Render bajo un dominio propio, disponible en [https://www.cocina360.soulware.site](https://www.cocina360.soulware.site).

<img src="../../../../img/capitulo_6/sprint_3/deploy/landing1.png">

**Web Application**

La aplicación web fue desplegada en Render, disponible en [https://www.app.cocina360.soulware.site](https://www.app.cocina360.soulware.site).

<img src="../../../../img/capitulo_6/sprint_3/deploy/web_app1.png">

**Backend**

El backend fue migrado de Railway a Render, exponiendo los servicios RESTful de todos los bounded contexts en [https://www.api.cocina360.soulware.site](https://www.api.cocina360.soulware.site).

<img src="../../../../img/capitulo_6/sprint_3/deploy/backend1.png">

**API Gateway**

El API Gateway fue migrado de Railway a Render, disponible en [https://api-gw-kanv.onrender.com](https://api-gw-kanv.onrender.com).

<img src="../../../../img/capitulo_6/sprint_3/deploy/api_gw1.png">

**Edge Gateway**

El Edge Gateway fue desplegado en Render, disponible en [https://edge-gw.onrender.com](https://edge-gw.onrender.com).

<img src="../../../../img/capitulo_6/sprint_3/deploy/edge_gw1.png">

**Aplicación Mobile**

La aplicación mobile fue distribuida a los evaluadores mediante Firebase App Distribution, sin necesidad de publicarla en las tiendas oficiales: [https://appdistribution.firebase.dev/i/a919fc07799effda](https://appdistribution.firebase.dev/i/a919fc07799effda)

<img src="../../../../img/capitulo_6/sprint_3/deploy/mobile_distribution1.png">
