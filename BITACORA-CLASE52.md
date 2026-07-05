# Bitácora Clase 52

## Datos

Nombre:LRIDER DAVID RAMOS CARO
Fecha:4/07/2026
Clase: 52
Rama GitHub: clase-52-dashboard-seguimiento

## Comunicaciones

¿Qué tarjeta se trabajó en ClickUp?
HU-09

¿Cuál es la diferencia entre ClickUp y el dashboard?
ClickUp sirve para gestionar el "cómo trabajamos" y las tareas del equipo, mientras que el dashboard sirve para visualizar los resultados de la plataforma y el impacto en la comunidad.

¿Qué evidencia demuestra que el dashboard funciona?
Cuando consultamos con login cerrado.

## Jurídico

¿Qué estados puede tener una petición?
borrador_generado
pendiente_revision
requiere_ajuste
revisado
listo_para_envio
enviado
cerrado

¿Por qué un borrador no debe tratarse como documento final?
Tratarlo como definitivo puede causar que se radique información errónea o incompleta, restándole seriedad al proceso y afectando la confianza del territorio.

¿Qué información no debe mostrarse en el dashboard?
-Datos sensibles.
-Documentos reales.
-Informacion imnecesaria.
-Confusion borrador/enviado.

Mostrar mas informacion no significa comunicar mejor.


## Tecnología

¿Qué archivos se crearon?
- `src/services/peticiones.service.js`
- `src/routes/dashboard.routes.js`
- `public/dashboard.html`
- `public/js/dashboard.js`

¿Qué ruta protegida se creó?
app.use("/api/dashboard", dashboardRoutes);

¿Qué datos se muestran en modo mock?
datos de pruebas cargados de forma manual

¿Qué prueba se hizo con login?
con login probamos el dashboar y que nos mostraba la tabla con la solicitud.

¿Qué prueba se hizo sin login?
al momento de seleccionar dashboar sin loguin no era posible mostrar lo que contenia el dashboar.

## Debate en clase

Respuesta personal a la pregunta debatida: 
Un dashboard centraliza las solicitudes evitando que se pierdan, asignando roles y estados claros (desde borrador hasta documento editable en ClickUp) para asegurar una trazabilidad total y que nada se duplique. Esto garantiza la responsabilidad del equipo en cada fase de revisión, impidiendo que un caso se cierre antes de tiempo y protegiendo la privacidad al no exponer datos sensibles públicamente.

## Evidencia

Commit realizado: git commit -m "Clase 52 agrega dashboard basico de seguimiento"

Estado final de la tarjeta ClickUp: en desarrollo.

Observaciones: