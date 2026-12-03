[English](#en) · [Español](#es)

<a id="en"></a>
## Client onboarding with ClickUp
Every booking creates the client record and alerts the team. When you close the deal, the client gets a welcome email nobody has to write.

### You need
- Cal.com (or another scheduler with webhooks)
- ClickUp with a client list and two custom fields: Email and Meeting link
- Slack and Gmail

### Set it up in 4 steps
1. Paste the **New booking** URL into your Cal.com webhooks.
2. Connect ClickUp, Slack and Gmail, and pick your list and channel.
3. Replace `YOUR_EMAIL_FIELD_ID` and `YOUR_MEETING_FIELD_ID` with your field IDs.
4. Change the booking link in **Send welcome email**.

### Improvements over the original
- The lookup uses the real booker's email (it used a fixed address).
- The welcome goes out only when the deal is won, not on any status change.
- The email finds the Email field by name, not by position.
- The task due date is the meeting date.

### How it works

**1 · A booking comes in**
Cal.com sends the booking. Looks up the client's email in ClickUp to avoid duplicate records.

**2 · Record + alert**
Creates the client task with email, meeting link and date, and alerts the sales team on Slack.

**3 · Welcome when the deal closes**
When the task moves to **won**, sends the welcome email with the kickoff booking link. Rename the status if yours is called something else.

![Workflow on the n8n canvas](screenshot.en.webp)

Import `workflow.en.json` in n8n: **Workflows > Import from file**.

_Original idea by **Nick Saraev**, founder of LeftClick. Workflow improved and documented by Felipe._

---

<a id="es"></a>
## Onboarding de clientes con ClickUp
Cada reserva crea la ficha del cliente y avisa al equipo. Cuando cierras el trato, el cliente recibe la bienvenida sin que nadie la escriba.

### Necesitas
- Cal.com (u otra agenda con webhooks)
- ClickUp con una lista de clientes y dos campos personalizados: Email y Meeting link
- Slack y Gmail

### Configúralo en 4 pasos
1. Copia la URL de **New booking** en los webhooks de Cal.com.
2. Conecta ClickUp, Slack y Gmail, y elige tu lista y tu canal.
3. Reemplaza `YOUR_EMAIL_FIELD_ID` y `YOUR_MEETING_FIELD_ID` por los IDs de tus campos.
4. Cambia el enlace de agenda en **Send welcome email**.

### Mejoras sobre la versión original
- La búsqueda usa el correo real de quien reserva (antes era un correo fijo).
- La bienvenida sale solo al ganar el trato, no con cualquier cambio de estado.
- El correo encuentra el campo Email por nombre, no por posición.
- La fecha de la tarea es la de la cita.

### Cómo funciona

**1 · Llega una reserva**
Cal.com avisa de la cita. Busca el correo del cliente en ClickUp para no crear fichas duplicadas.

**2 · Ficha + aviso**
Crea la tarea del cliente con correo, enlace de la reunión y fecha, y avisa al equipo comercial en Slack.

**3 · Bienvenida al cerrar**
Cuando la tarea pasa a **won**, envía el correo de bienvenida con el enlace para agendar el arranque. Cambia el nombre del estado si en tu ClickUp se llama distinto.

![Flujo en el lienzo de n8n](screenshot.es.webp)

Importa `workflow.es.json` en n8n: **Workflows > Import from file**.

_Idea original de **Nick Saraev**, fundador de LeftClick. Flujo mejorado y documentado por Felipe._
