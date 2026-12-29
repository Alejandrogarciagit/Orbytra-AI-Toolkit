# Orbytra FAQ Assistant para n8n

Asistente básico en español con respuestas predefinidas. Es una plantilla basada en reglas, sin modelo de IA ni memoria conversacional. Recibe mensajes por HTTP POST y devuelve JSON. Usa tres nodos integrados de n8n (Webhook, Code y Respond to Webhook). No requiere claves, servicios externos ni una base de datos. No incluye interfaz de chat.

## Instalación y prueba local

1. Abre tu instancia local de n8n. Si aún no tienes una y dispones de Docker, ejecuta `docker run --rm -it -p 127.0.0.1:5678:5678 -v orbytra_faq_n8n:/home/node/.n8n docker.n8n.io/n8nio/n8n`. Abre http://localhost:5678 y completa la configuración inicial.
2. Crea un workflow vacío. En el menú de tres puntos, elige **Import from File**, selecciona `orbytra-faq-assistant.json` y guarda.
3. Abre **Recibir mensaje** y pulsa **Listen for test event**. Deja el workflow inactivo. Si la URL de prueba que muestra n8n difiere de la del ejemplo, usa la de tu instancia.
4. En otra terminal, ejecuta este ejemplo con datos ficticios.

```bash
curl -i -X POST 'http://localhost:5678/webhook-test/orbytra-faq-demo' \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"11111111-1111-4111-8111-111111111111","message":"¿Qué eres?"}'
```

La respuesta esperada es HTTP 200 con este cuerpo.

```json
{
  "success": true,
  "text": "Soy Orbytra FAQ Assistant, un asistente de ejemplo para n8n.",
  "intent": "INFO_GENERAL",
  "session_id": "11111111-1111-4111-8111-111111111111",
  "conversation_status": "active",
  "close_conversation": false,
  "products": [],
  "resources": [],
  "missing_field": null,
  "error_code": null
}
```

## Uso y personalización

Vuelve a iniciar la escucha antes de cada prueba. Cambia `message` por «hola», «ayuda», «qué eres», «cómo funcionas», «gracias» o «adiós». La comparación ignora tildes, mayúsculas y signos de puntuación. «Adiós» devuelve `close_conversation: true`. Una consulta desconocida devuelve una sugerencia de ayuda con `intent: FUERA_DE_TEMA`.

El cuerpo debe incluir un `session_id` con formato UUID y un `message` de hasta 1000 unidades UTF-16 que no esté vacío ni contenga solo espacios. Si falta un campo o es inválido, el flujo responde con HTTP 400 y los campos `success`, `text` y `error_code` (`INVALID_SESSION` o `INVALID_MESSAGE`). Los campos adicionales se ignoran.

Para añadir respuestas, edita el mapa `answers` en **Validar y responder**. Usa claves en minúsculas sin tildes ni puntuación. Por ejemplo, añade `['horario', 'Consulta el horario en nuestra web.'],` antes de la entrada de despedida.

## Privacidad

Cada petición es independiente. El identificador se devuelve al cliente y no autentica al usuario. El flujo solicita a n8n que no guarde ejecuciones, pero los datos pueden verse durante las pruebas o aparecer en registros de infraestructura. Usa datos ficticios. El webhook no tiene autenticación ni límites de frecuencia. Configura ambos antes de exponerlo a Internet.
