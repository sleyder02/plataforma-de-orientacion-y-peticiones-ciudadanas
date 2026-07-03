# Bitácora Clase 51

## Datos

Nombre:LEIDER DAVID RAMOS CARO
Fecha:2/07/2026
Clase: 51
Rama GitHub: clase-51-login-roles

## Comunicaciones

¿Qué tarjeta se trabajó en ClickUp?
HU-08

¿Qué significa iniciar una nueva iteración Scrumban?
Significa revisar y reordenar el backlog para seleccionar las tareas prioritarias que se moverán al tablero Kanban, asegurando un flujo continuo de trabajo y ajustando los límites de tareas en progreso (WIP) según la capacidad actual del equipo.


¿Qué roles tendrá el sistema?
Ciudadano, Revisor, Administrador.

## Jurídico

¿Por qué es importante controlar el acceso?
Controlar el acceso es vital para garantizar la seguridad y privacidad de los datos, asegurando que solo los usuarios autorizados ingresen al sistema y evitando que personas no autorizadas modifiquen, filtren o eliminen información crítica.

¿Qué diferencia hay entre ruta pública y ruta protegida?
Una ruta pública permite el acceso libre a cualquier usuario sin necesidad de autenticación (como el inicio de sesión), mientras que una ruta protegida exige una sesión activa o un token válido para resguardar la información confidencial.

¿Qué límites tiene este login de práctica?


## Tecnología

¿Qué archivos se crearon?
 BITACORA-CLASE51.md
        README-clase51.md
        public/img/
        public/js/login.js
        public/js/zona-protegida.js
        public/login.html
        public/zona-protegida.html
        src/data/
        src/middleware/
        src/routes/auth.routes.js

¿Qué usuarios de práctica existen?
ciudadano@example.com / 123456 / ciudadano
- revisor@example.com / 123456 / revisor
- admin@example.com / 123456 / admin

¿Qué ruta valida credenciales?

modificamos donde dice password y nos endevolvera ruta incorrecta

o auth.routes.js

¿Qué prueba se hizo con credenciales correctas?
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "123456"
  }'

¿Qué prueba se hizo con credenciales incorrectas?
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "1234567" "ESTA"
  }'
## Debate en clase

Respuesta personal a la pregunta debatida:
Se vulneraría gravemente la privacidad y confidencialidad de los ciudadanos, exponiendo datos personales y sensibles a filtraciones o fraudes. Además, se perdería el control sobre la integridad de la información, aumentando el riesgo de modificaciones no autorizadas, suplantación de identidad y serios problemas legales para el sistema.

## Evidencia

Commit realizado:git commit -m "Clase 51 agrega login simple y roles de practica"

Estado final de la tarjeta ClickUp: terminada

Observaciones: