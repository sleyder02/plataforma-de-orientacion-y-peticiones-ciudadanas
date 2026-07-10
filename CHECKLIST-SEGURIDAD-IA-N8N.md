# Checklist de Seguridad IA/n8n - Semana 10

## Variables y secretos

- [NO ] `.env` no está en GitHub.
- [SI ] `.gitignore` contiene `.env`.
- [NO ] No se subieron API keys.
- [ NO] No se subieron tokens de Telegram.
- [NO ] No se subieron claves compartidas.
- [ NO] Las credenciales se guardan en n8n o entorno seguro.

## IA

- [NO ] No se envían datos reales a DeepSeek.
- [NO ] No se envían datos sensibles.
- [ SI] El prompt prohíbe inventar hechos.
- [SI ] El prompt prohíbe inventar pruebas.
- [ SI] El texto generado se considera borrador.

## n8n

- [SI ] Webhook documentado.
- [NO ] URL de prueba no se publica con datos sensibles.
- [SI ] URL de producción queda pendiente o protegida.
- [NO ] Se usa clave compartida si aplica.
- [SI ] Se documentan bloqueos.

## Google

- [NO ] Google Docs no se comparte públicamente con datos reales.
- [NO ] Google Sheets no guarda secretos.
- [ SI] Solo se usan datos de práctica.

## Telegram

- [SI ] El mensaje es no sensible.
- [NO ] No se envía texto completo.
- [NO ] No se envían documentos de identidad.
- [NO ] No se envían hechos delicados.