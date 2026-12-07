# n8n workflows · Juan Bautista Antonio Romano

**AI Automation Engineer** · n8n · Python · Node.js · LLMs

[Demos interactivas](https://demos-juanromano.pages.dev/automatizaciones/) · [Portfolio](https://demos-juanromano.pages.dev/portfolio/) · [LinkedIn](https://www.linkedin.com/in/juanromano-ia/)

*Español abajo · English below*

Tres flujos de n8n tomados de mi trabajo real y preparados para mostrar: documentados dentro del lienzo, con reintentos, con manejo de errores y sin claves ni datos privados.

| Flujo | Qué resuelve | Integraciones |
|---|---|---|
| [Chatbot con IA para Telegram y web](flujos/chatbot-ia-telegram-y-web.json) | Un asistente que responde con la información real del negocio, toma pedidos y agenda turnos | Telegram, webhook, Google Sheets (Apps Script), Gemini |
| [Regalo por privado a quien comenta en Instagram](flujos/instagram-regalo-por-comentario.json) | Convierte comentarios con palabra clave en un mensaje privado con un recurso | Instagram Graph API |
| [Aviso de errores](flujos/aviso-de-errores.json) | Avisa por Telegram cuando cualquier flujo se corta | Error Trigger, Telegram |

---

## 1. Chatbot con IA para Telegram y web

Un mismo asistente atiende Telegram y el chat de una página web. Responde **solo** con el catálogo y las preguntas frecuentes de una planilla, recuerda la conversación de cada cliente y, cuando junta todos los datos, anota el pedido o el turno en la planilla.

```mermaid
flowchart LR
  T[Telegram<br/>webhook] --> N1[Mensaje de Telegram]
  W[Chat web<br/>POST] --> N2[Mensaje web]
  N1 --> U[Entrada unificada]
  N2 --> U
  U --> F{¿Tiene texto?}
  F --> C[Configuración]
  C --> P[Leer catálogo] --> Q[Leer preguntas frecuentes]
  Q --> A[Armar pedido a Gemini] --> G[Gemini<br/>JSON con esquema]
  G --> E[Entender respuesta<br/>+ memoria por cliente]
  E --> H{¿Hay que anotar algo?}
  H -- sí --> S[(Planilla:<br/>pedidos y turnos)]
  E --> R{¿Telegram o web?}
  R --> RT[Responder en Telegram]
  R --> RW[Responder en la web]
```

**Decisiones de diseño**
- **Una sola lógica para dos canales.** Cada canal se normaliza a la misma forma (`canal`, `chatId`, `nombre`, `texto`); agregar WhatsApp es sumar una entrada más.
- **Salida estructurada.** Gemini responde en JSON con un esquema fijo (`respuesta`, `accion`, datos del pedido o del turno), así el flujo decide qué guardar sin interpretar texto libre.
- **Sin inventar.** El prompt solo usa la información de la planilla; si algo no está, el asistente dice que lo consulta con el equipo.
- **Memoria acotada.** Guarda los últimos mensajes de cada persona y los datos que ya dio (nombre, contacto) para no volver a pedirlos.
- **Tolerante a fallas.** Cada llamada externa reintenta 3 veces. Si Gemini sigue sin responder, el cliente recibe un mensaje de respaldo en lugar de quedarse sin respuesta.

## 2. Regalo por privado a quien comenta en Instagram

Cada 5 minutos revisa los comentarios de los últimos reels. Si alguien comenta una palabra clave (por ejemplo `CHATBOT`), le manda por mensaje privado el recurso prometido.

```mermaid
flowchart LR
  S[Cada 5 minutos] --> C[Configuración<br/>palabras y regalos]
  C --> M[Mi cuenta] --> R[Reels recientes] --> X[Separar reels] --> K[Comentarios]
  K --> F[Filtrar palabras clave]
  F --> D[Mandar mensaje privado]
  D -- aceptado --> OK[Marcar respondidos]
  D -- rechazado --> NO[Queda para la<br/>próxima vuelta]
```

**Decisiones de diseño**
- **Configuración separada de la lógica.** Las palabras clave, los regalos y el texto se editan en un solo nodo.
- **Nunca dos veces al mismo comentario.** Los respondidos se guardan en los datos del flujo (los últimos 2000).
- **Solo se marca lo que salió.** Si Instagram rechaza un mensaje, no se marca y se reintenta en la próxima vuelta.
- **Respeta las reglas de la API.** Solo comentarios de menos de 7 días, nunca los propios, y de a un mensaje cada 4 segundos.

## 3. Aviso de errores

Un flujo chico que se elige en **Settings → Error workflow** de los otros. Si alguno se corta, llega un Telegram con el nombre del flujo, el nodo que falló, el error y el link a la ejecución.

---

## Cómo importarlos

1. En n8n: **Workflows → Import from file** y elegí el JSON.
2. Creá las credenciales (Telegram, Gemini, encabezado con el token de Instagram) y asignalas donde dice `<tu credencial>`.
3. Completá el nodo **Configuración** de cada flujo y el `TU_CHAT_ID` del aviso de errores.
4. En cada flujo, elegí **Aviso de errores** en *Settings → Error workflow*.

> El negocio del chatbot (una pastelería) es de ejemplo. Las claves, tokens, links de planillas e historiales se quitaron antes de publicar.

---

## English

Three n8n workflows taken from my real work and prepared to share: documented on the canvas with sticky notes, with retries and error handling, and with all keys and private data removed.

- **AI chatbot for Telegram and web.** One assistant serves both channels, answers only from the business data stored in a Google Sheet, remembers each customer's conversation, and logs orders and bookings. Gemini returns structured JSON against a fixed schema, so the workflow never parses free text. If Gemini fails after 3 retries, the customer still gets a fallback reply.
- **Instagram comment-to-DM.** Every 5 minutes it checks recent reels. When a comment contains a keyword, it sends the promised resource by direct message. Only messages Instagram accepted are marked as done; rejected ones are retried on the next run.
- **Error alert.** Set as the *Error workflow* of the others. If one breaks, a Telegram message arrives with the workflow, node, error, and execution link.

Import with **Workflows → Import from file**, add your credentials, and fill in each **Configuración** (settings) node.
