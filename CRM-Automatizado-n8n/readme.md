# CRM - Automatización de captura y seguimiento de leads con n8n

Proyecto de automatización de un CRM básico desarrollado con **n8n**, **Google Sheets** y **Telegram**.

El objetivo es automatizar la recepción de clientes potenciales, almacenar sus datos y realizar un seguimiento automático para evitar que los leads queden sin respuesta.

## Funcionalidades

- Captura de leads mediante un Webhook HTTP.
- Validación de los datos obligatorios.
- Registro automático de clientes en Google Sheets.
- Notificación por Telegram cuando se registra un nuevo lead.
- Seguimiento automático de leads después de 24 horas.
- Actualización del estado del recordatorio para evitar envíos duplicados en condiciones normales.
- Registro de errores para facilitar el diagnóstico de fallos.

## Tecnologías utilizadas

- **n8n:** creación y ejecución de los workflows.
- **Google Sheets:** almacenamiento de clientes potenciales y registro de errores.
- **Telegram Bot API:** envío de notificaciones y recordatorios.
- **Webhooks HTTP:** recepción de nuevos leads.

## Arquitectura

El proyecto está dividido en dos workflows independientes.

### 1. CRM - Captura de leads

#### Vista del workflow

![Workflow de captura de leads](screenshots/01-crm-captura-leads.png)

Archivo: `workflows/01-crm-captura-leads.json`

Flujo principal:

`Webhook → IF → Google Sheets → Telegram → Respond to Webhook`

Funcionamiento:

1. Recibe los datos del cliente mediante una petición HTTP POST.
2. Comprueba que estén presentes los campos obligatorios: nombre, teléfono y email.
3. Si los datos son válidos, registra el lead en Google Sheets.
4. Envía una notificación por Telegram.
5. Devuelve una respuesta HTTP indicando el resultado de la operación.

También contempla ramas de error para manejar problemas durante el registro en Google Sheets o el envío de la notificación.

### 2. CRM - Seguimiento automático de leads

#### Vista del workflow

![Workflow de seguimiento de leads](screenshots/02-crm-seguimiento-leads.png)

Archivo: `workflows/02-crm-seguimiento-leads.json`

Flujo principal:

`Schedule Trigger → Google Sheets → IF → Telegram → Update Row`

Funcionamiento:

1. Se ejecuta automáticamente cada hora.
2. Consulta los leads cuyo estado sea `nuevo` y cuyo campo `recordatorio_enviado` sea `no`.
3. Comprueba si transcurrieron al menos 24 horas desde la fecha de registro.
4. Si corresponde, envía un recordatorio por Telegram.
5. Actualiza el campo `recordatorio_enviado` a `si`.
6. Verifica que la actualización se haya realizado correctamente.

El workflow también contempla errores de Telegram, fallos de actualización en Google Sheets y casos en los que la actualización no puede confirmarse.

## Estructura de Google Sheets

El proyecto utiliza un documento de Google Sheets con dos pestañas.

### Clientes

| Columna | Descripción |
|---|---|
| nombre | Nombre del cliente |
| telefono | Teléfono de contacto |
| email | Correo electrónico |
| consulta | Motivo de la consulta |
| fecha | Fecha de registro |
| estado | Estado del lead |
| recordatorio_enviado | Indica si se envió el recordatorio |

### Errores

| Columna | Descripción |
|---|---|
| fecha | Fecha del error |
| email | Email asociado al lead |
| nodo | Nodo donde ocurrió el problema |
| error | Descripción del error |
| workflow | Workflow donde ocurrió |

## Instalación y configuración

### Requisitos

- Una instancia de n8n.
- Una cuenta de Google con acceso a Google Sheets.
- Un bot de Telegram creado mediante BotFather.
- Un documento de Google Sheets con las pestañas y columnas indicadas anteriormente.

### Importar los workflows

1. Abrir n8n.
2. Seleccionar la opción de importar workflow desde archivo.
3. Importar los archivos JSON ubicados en la carpeta `workflows`.
4. Configurar las credenciales de Google Sheets y Telegram.
5. Seleccionar el documento y la pestaña correspondientes en los nodos de Google Sheets.
6. Reemplazar los placeholders de configuración:
   - ID del documento de Google Sheets.
   - ID de la pestaña Clientes.
   - ID de la pestaña Errores (en el workflow de seguimiento).
   - Chat ID de Telegram.
7. Guardar y probar ambos workflows.

Los archivos JSON están sanitizados para compartirlos públicamente. No contienen las credenciales ni los identificadores privados de la instancia original.

### Ejemplo de petición HTTP

El workflow de captura recibe una petición POST con un cuerpo JSON como el siguiente:

```json
{
  "nombre": "Juan Pérez",
  "telefono": "1123456789",
  "email": "juan@example.com",
  "consulta": "Estoy interesado en sus servicios"
}
```

Los campos `nombre`, `telefono` y `email` son obligatorios. El campo `consulta` es opcional.

En una instancia local de n8n, la URL del webhook tendrá un formato similar a:

`http://localhost:5678/webhook/crm-captura-leads`

La URL definitiva dependerá de la configuración de la instancia.

## Pruebas realizadas

Se realizaron pruebas funcionales de los principales escenarios:

- Registro correcto de un nuevo lead.
- Rechazo de solicitudes con datos obligatorios faltantes.
- Envío de notificaciones por Telegram.
- Manejo de errores de Google Sheets.
- Manejo de errores de Telegram.
- Detección de leads que cumplen las 24 horas.
- Envío y registro del recordatorio.
- Verificación de la actualización en Google Sheets.
- Comprobación de que no se vuelva a enviar un recordatorio cuando ya figura como enviado.

## Limitaciones conocidas

- La instancia local de n8n debe permanecer en ejecución para que los workflows funcionen.
- Para recibir peticiones desde sistemas externos se necesita una URL pública o un servicio de hosting.
- Si Telegram envía correctamente un recordatorio, pero después falla la actualización en Google Sheets, existe la posibilidad de que el siguiente ciclo vuelva a enviar el mensaje.
- Las pruebas realizadas fueron funcionales y locales. El proyecto no se presenta como una implementación productiva desplegada.

## Objetivo del proyecto

Este proyecto busca demostrar la aplicación práctica de herramientas de automatización para resolver tareas habituales de gestión comercial, como la captura de clientes potenciales, las notificaciones y el seguimiento automático.