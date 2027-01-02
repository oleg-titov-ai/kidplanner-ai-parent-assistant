# Descripción del proyecto — KidPlanner

## Resumen

**KidPlanner** es un proyecto de referencia para un asistente de inteligencia artificial para padres en Telegram.

El caso de uso previsto es ayudar con preguntas cotidianas sobre rutinas, sueño, actividades, aprendizaje y organización familiar. La arquitectura propone n8n para coordinar los flujos, PostgreSQL para guardar usuarios e historial, y una API de IA para generar respuestas. El repositorio demuestra el diseño, no un asistente en funcionamiento.

El repositorio incluye un esquema de demostración en PostgreSQL, datos sintéticos y un [flujo de ejemplo de n8n](../n8n/workflow-placeholder.json) inactivo y sin conexiones entre nodos. Las integraciones deben configurarse y probarse localmente.

## Funciones previstas

- respuestas de IA para preguntas de padres;
- memoria de conversaciones en PostgreSQL;
- límites de solicitudes por usuario o tarifa;
- consejos diarios automáticos;
- integración con pagos mediante webhooks;
- coordinación de flujos en n8n;
- configuración de demostración sin secretos reales.

## Flujo principal

```text
Padre en Telegram
        ↓
Bot de Telegram
        ↓
Trigger de Telegram en n8n
        ↓
Comprobación de usuario y límite
        ↓
Solicitud a la API de IA
        ↓
Guardado del historial e incremento del contador
        ↓
Respuesta en Telegram
```

Si no quedan solicitudes, el flujo previsto informa del límite y ofrece un paquete adicional sin llamar a la API de IA. Los contadores del esquema de demostración no implementan un reinicio diario; una fila de pago de ejemplo tampoco acredita solicitudes automáticamente. La normalización de ejemplo no conserva el identificador original de la actualización de Telegram. Antes de conectar el flujo, comprueba con una actualización sintética repetida que no se descuenten dos solicitudes ni se duplique el historial. Consulta las [notas del flujo](../n8n/workflow-notes.md) para los criterios de validación de pagos y los [mensajes de ejemplo](../bot/telegram-message-examples.md) para distinguir la política prevista del estado actual.

Para los consejos diarios, el [esquema de demostración](../sql/001_schema.sql) contiene un catálogo de consejos y el campo `last_sent_at` del usuario, pero no una tabla de historial de entregas por destinatario. El flujo de ejemplo tiene un disparador cada 24 horas y un nodo de Telegram con destinatario y texto fijos de demostración, sin selección de usuarios o consejos. No configura un horario por zona horaria ni registra las entregas. Define la fecha local de entrega y prueba destinatarios sintéticos activos e inactivos y la repetición del disparador antes de conectar esta rama. El registro de intentos, resultados y reintentos sigue pendiente.

## Tecnologías

- Telegram Bot API
- n8n
- PostgreSQL
- OpenAI API
- webhooks de pago

## Valor del proyecto

KidPlanner puede utilizarse como:

- bot por suscripción;
- asistente para comunidades de padres;
- herramienta para especialistas en crianza;
- plantilla white-label;
- ejemplo de producto de IA con automatización y base de datos.

## Seguridad

El repositorio no debe contener:

- tokens reales;
- claves API;
- identificadores reales de usuarios;
- mensajes privados;
- datos de pago;
- credenciales de PostgreSQL;
- URLs de webhooks de producción.
