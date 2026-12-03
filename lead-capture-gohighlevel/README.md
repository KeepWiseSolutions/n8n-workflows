[English](#en) · [Español](#es)

<a id="en"></a>
## Lead capture to GoHighLevel
Everyone who fills in your website form lands in your CRM, with no duplicates, tagged, and with an alert to your team.

### You need
- A GoHighLevel sub-account
- Slack
- A web form that sends `name`, `email` and `phone`

### Set it up in 4 steps
1. Connect your GoHighLevel (OAuth) and Slack credentials.
2. In **Search Existing Contact**, enter your sub-account Location ID.
3. Pick the Slack channels in both alert nodes.
4. Paste the webhook production URL into your form and activate the workflow.

Change the `new-lead` tag in **Apply Tag** if your sequences use a different one.

### How it works

**1 · Receive and validate**
Your website form sends name, email and phone to this webhook.
If name or email is missing, it alerts Slack and creates nothing.

**2 · No duplicates**
Looks up the contact in GoHighLevel by email or phone.
Updates it if it exists, creates it if it does not.

**3 · Tag and notify**
Adds the new-lead tag so your GoHighLevel sequences start, and alerts the team on Slack.

![Workflow on the n8n canvas](screenshot.en.webp)

Import `workflow.en.json` in n8n: **Workflows > Import from file**.

---

<a id="es"></a>
## Captura de leads en GoHighLevel
Cada persona que llena el formulario de tu sitio queda en tu CRM, sin duplicados, etiquetada y con aviso al equipo.

### Necesitas
- Una cuenta de GoHighLevel (subcuenta)
- Slack
- Un formulario web que envíe `name`, `email` y `phone`

### Configúralo en 4 pasos
1. Conecta tus credenciales de GoHighLevel (OAuth) y Slack.
2. En **Search Existing Contact** pon el ID de tu subcuenta (Location ID).
3. Elige los canales de Slack en los dos nodos de aviso.
4. Copia la URL de producción del webhook en tu formulario y activa el flujo.

Cambia la etiqueta `new-lead` en **Apply Tag** si tus secuencias usan otra.

### Cómo funciona

**1 · Recibe y valida**
El formulario de tu sitio envía nombre, correo y teléfono a este webhook.
Si falta el nombre o el correo, avisa en Slack y no crea nada.

**2 · Sin duplicados**
Busca el contacto en GoHighLevel por correo o teléfono.
Si ya existe, lo actualiza. Si no, lo crea.

**3 · Etiqueta y avisa**
Agrega la etiqueta new-lead para disparar tus secuencias en GoHighLevel y avisa al equipo en Slack.

![Flujo en el lienzo de n8n](screenshot.es.webp)

Importa `workflow.es.json` en n8n: **Workflows > Import from file**.
