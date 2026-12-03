[English](#en) · [Español](#es)

<a id="en"></a>
## WhatsApp shifts
Automatic reminders and confirmations on WhatsApp, with every shift's status kept up to date in Google Sheets. Works for team shifts or, with small changes, for patient and client appointments.

### You need
- WhatsApp Business Cloud API (Meta)
- Google Sheets with a **Shifts** tab: `Shift ID`, `Employee Name`, `Phone`, `Shift Start`, `Status`
- An OpenAI API key

### Set it up in 4 steps
1. Connect WhatsApp, Google Sheets and OpenAI.
2. Enter your WhatsApp Business Phone Number ID in **Send Reminder** and **Send WhatsApp Reply**.
3. Pick your shifts sheet in the Google Sheets nodes.
4. Set the webhook URL in Meta and activate the workflow.

Review the message texts and adapt them to your team's language.

### How it works

**1 · Daily reminder**
Every day at 8 a.m. it reads the shifts sheet and messages everyone with a shift in the next 24 hours on WhatsApp.

**2 · Find the next shift**
When someone replies, it looks up their number in the sheet and picks their next upcoming shift.

**3 · Understand and reply**
AI detects whether the person confirms, asks for a change or cancels. It updates the sheet and replies on WhatsApp.

![Workflow on the n8n canvas](screenshot.en.webp)

Import `workflow.en.json` in n8n: **Workflows > Import from file**.

---

<a id="es"></a>
## Turnos por WhatsApp
Recordatorios automáticos y confirmaciones por WhatsApp, con el estado de cada turno siempre al día en Google Sheets. Sirve para turnos de equipo o, con pocos cambios, para citas de pacientes y clientes.

### Necesitas
- WhatsApp Business Cloud API (Meta)
- Google Sheets con una hoja **Shifts**: `Shift ID`, `Employee Name`, `Phone`, `Shift Start`, `Status`
- Una clave de OpenAI

### Configúralo en 4 pasos
1. Conecta WhatsApp, Google Sheets y OpenAI.
2. Pon el Phone Number ID de tu WhatsApp Business en **Send Reminder** y **Send WhatsApp Reply**.
3. Elige tu hoja de turnos en los nodos de Google Sheets.
4. Configura la URL del webhook en Meta y activa el flujo.

Revisa los textos de los mensajes y tradúcelos al idioma de tu equipo.

### Cómo funciona

**1 · Recordatorio diario**
Todos los días a las 8 a. m. lee la hoja de turnos y escribe por WhatsApp a cada persona con turno en las próximas 24 horas.

**2 · Encuentra el próximo turno**
Cuando alguien responde, busca su número en la hoja y toma su siguiente turno pendiente.

**3 · Entiende y responde**
La IA identifica si la persona confirma, pide un cambio o cancela. Actualiza el estado en la hoja y le contesta por WhatsApp.

![Flujo en el lienzo de n8n](screenshot.es.webp)

Importa `workflow.es.json` en n8n: **Workflows > Import from file**.
