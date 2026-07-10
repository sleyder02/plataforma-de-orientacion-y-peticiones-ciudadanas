# Bitácora Clase 55
```

## Datos

Nombre:LEIDER DAVID RAMOS CARO
Fecha:9/07/2026
Clase: 55
Rama GitHub: clase-55-cierre-final-export-word

## Comunicaciones

¿Qué evidencias finales se entregaron?

¿Qué tarjeta se cerró en ClickUp?
HU-12

¿Cómo presentarías la demo?
Borrador con mejoras futuras y app web funcional para produccion.

## Jurídico

¿Por qué el Word es un borrador editable?
Porque el derecho de petición genérico que emite la app necesita adaptarse a las particularidades de cada territorio o caso concreto. El formato Word (.docx) permite al veedor o ciudadano añadir pruebas específicas, ajustar los hechos del reporte y corregir la redacción final de manera sencilla antes de su radicación oficial.

¿Por qué no se debe enviar por Telegram?
Porque Telegran lo usamos como medio para notificacion sencilla

¿Qué advertencia debe conservar?
El documento debe conservar la advertencia de que es una guía orientativa y no un concepto jurídico definitivo, eximiendo de responsabilidad a la plataforma por el resultado final del trámite

## Tecnología

¿Qué ruta descarga el Word?

touch src/routes/documentos.routes.js

¿Qué archivo genera el documento?
touch src/services/word.service.js
¿Qué prueba hiciste?
curl -L http://localhost:3000/api/documentos/peticiones/1/word \
  -H "Authorization: Bearer token-practica-3-admin" \
  --output peticion-demo.docx
## Debate en clase

Respuesta personal:
Es más seguro porque centraliza el archivo en la plataforma bajo un control de acceso y roles estrictos, evitando la exposición por mensajería de datos personales. Telegram se limita a notificar alertas sin manejar información sensible, asegurando la protección de datos, la trazabilidad del reporte y la seguridad del proceso antes de su revisión jurídica.

## Evidencia

Commit realizado:git commit -m "Clase 55 cierra modulo con exportacion word y evidencias finales"

Estado final de ClickUp:completado

Observaciones: