A lo largo del proyecto la estrategia de despliegue evolucionó de una combinación de proveedores (Vercel para el frontend estático y Azure para el backend durante el Sprint 1, migrando a Railway durante el Sprint 2) hacia una plataforma unificada. Para la entrega final, todos los servicios web se despliegan en **Render**, aprovechando su integración nativa con GitHub para desplegar directamente desde cada repositorio sin necesidad de infraestructura intermedia.

* **Despliegue basado en Git (Git-based Deploys):** Cada repositorio está vinculado a un servicio de Render (Static Site para el frontend, Web Service para las APIs). Render observa la rama de despliegue configurada en cada repositorio (`main`) y, ante cada *push*, dispara automáticamente un nuevo build y despliegue de la última versión, sin requerir un pipeline de CI/CD adicional gestionado por el equipo.

* **Servicios desplegados:**

  * **Landing Page:** [https://www.cocina360.soulware.site](https://www.cocina360.soulware.site)
  * **Web Application:** [https://www.app.cocina360.soulware.site](https://www.app.cocina360.soulware.site)
  * **Backend:** [https://www.api.cocina360.soulware.site](https://www.api.cocina360.soulware.site)
  * **API Gateway:** [https://api-gw-kanv.onrender.com](https://api-gw-kanv.onrender.com)
  * **Edge Gateway:** [https://edge-gw.onrender.com](https://edge-gw.onrender.com)

* **Aplicación Mobile:** Al ser una aplicación nativa, no se despliega en Render. Se distribuye mediante **Firebase App Distribution**, que permite entregar builds de prueba directamente a los dispositivos de los evaluadores sin pasar por las tiendas oficiales de aplicaciones.

* **Dispositivo IoT (Embedded) y Edge Application:** Se ejecutan directamente sobre el hardware embebido y el gateway local respectivamente, por lo que no requieren un despliegue en la nube.
