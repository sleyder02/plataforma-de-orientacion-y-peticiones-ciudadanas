# Bitácora Clase 54

## Datos

Nombre:LEIDER DAVID RAMOS CARO
Fecha:8/07/2026
Clase: 54
Rama GitHub: clase-54-rutas-territoriales-documento-editable

## Comunicaciones

¿Qué tarjeta se trabajó en ClickUp?
HU-11

¿Qué significa orientar al ciudadano?
Orientar al ciudadano significa guiarlo de forma clara, accesible y empática, explicándole sus derechos, los pasos de un trámite o cómo usar una herramienta para que pueda resolver sus necesidades sin barreras ni tecnicismos innecesarios.

¿Qué mensaje de ayuda te pareció más claro?
Orientacion sobre querella policiva

## Jurídico

¿Cuál es la diferencia entre derecho de petición y querella policiva?
El derecho de petición es una solicitud respetuosa a cualquier autoridad para pedir información o resolver una queja general, mientras que la querella policiva es una acción legal específica ante un inspector de policía para resolver conflictos vecinales o proteger la posesión de un bien.

¿Qué entidades pueden orientar en territorio?
PERSONERIA, DEFENSORIA DEL PUEBLO, COMISARIA DE FAMILIA Y INSPECCION DE POLICIA.

¿Por qué la plataforma no debe decidir competencia definitiva?
Porque definir la competencia definitiva es una facultad legal exclusiva de las autoridades públicas; la plataforma solo orienta, clasifica y automatiza el flujo según los datos del ciudadano sin suplantar las funciones del Estado.

## Tecnología

¿Qué archivos se modificaron?
- `public/peticion.html`
- `public/js/peticion.js`
- `src/services/documento.service.js`
- `src/routes/peticiones.routes.js`
- `src/services/peticiones.service.js`
- `docs/orientacion-rutas-territoriales.md`
- `docs/documento-editable-google-docs-word.md`

¿Qué tipos de solicitud se agregaron?
derecho_peticion
- informacion_publica
- copias
- estado_tramite
- orientacion_ruta
- querella_policiva

¿Qué hace documento.service.js?
Este archivo sirve para crear un borrador de documento de una petición o solicitud, usando datos como nombre, asunto, correo y texto de la solicitud. Lo que hace es armar una plantilla lista para mostrar o usar después. También deja claro que ese borrador todavía está en modo de prueba y no está conectado de verdad con Google Docs o Word.

¿El documento editable funcionó real o mock?
MODO MOCK

## Debate en clase

Respuesta personal a la pregunta debatida:
Porque el ciudadano necesita comprender el trasfondo legal y los pasos a seguir; si la plataforma solo descarga el documento sin explicar la ruta de radicación ni ante quién presentarlo, la solicitud se perderá por falta de orientación.

## Evidencia

Commit realizado:git commit -m "Clase 54 mejora rutas territoriales y documento editable"

Estado final de la tarjeta ClickUp:completada

Observaciones: