[English](#en) · [Español](#es)

<a id="en"></a>
## AI email triage and replies
Your inbox sorts itself: AI answers routine emails, drafts the sensitive ones and alerts you to sales leads and urgent messages.

### You need
- Gmail
- An OpenAI API key
- Google Sheets (log), Slack (alerts) and Airtable (contacts)

### Set it up in 4 steps
1. Connect your Gmail, OpenAI, Google Sheets, Slack and Airtable credentials.
2. In **Draft Reply**, replace the FAQ block with your business's real FAQ.
3. Pick the log sheet, the Slack channel and the contacts table.
4. Test it with a few sample emails, then activate it.

The AI never makes up prices, dates or policies: anything outside your FAQ goes to a person.

### How it works

**1 · Read and classify**
Every new email is classified as support, sales lead, invoice or spam, and flagged if urgent.
Spam is just marked as read.

**2 · Reply or leave a draft**
The AI writes using ONLY your FAQ.
Routine emails get a reply. Refunds, complaints, legal topics or anything outside the FAQ become a draft for a person to review.

**3 · Log and alert**
Logs every conversation in Google Sheets. Sales leads and urgent emails trigger a Slack alert and are saved to Airtable.

![Workflow on the n8n canvas](screenshot.en.webp)

Import `workflow.en.json` in n8n: **Workflows > Import from file**.

---

<a id="es"></a>
## Correo clasificado y respondido con IA
Tu bandeja se ordena sola: la IA responde lo rutinario, deja en borrador lo delicado y te avisa de ventas y urgencias.

### Necesitas
- Gmail
- Una clave de OpenAI
- Google Sheets (registro), Slack (avisos) y Airtable (contactos)

### Configúralo en 4 pasos
1. Conecta tus credenciales de Gmail, OpenAI, Google Sheets, Slack y Airtable.
2. En **Draft Reply** reemplaza el bloque FAQ por las preguntas frecuentes reales de tu negocio.
3. Elige la hoja de registro, el canal de Slack y la tabla de contactos.
4. Pruébalo con unos correos de ejemplo y luego actívalo.

La IA nunca inventa precios, fechas ni políticas: si no está en tus preguntas frecuentes, lo revisa una persona.

### Cómo funciona

**1 · Lee y clasifica**
Cada correo nuevo se clasifica como soporte, venta, factura o spam, y se marca si es urgente.
El spam solo se marca como leído.

**2 · Responde o deja borrador**
La IA redacta usando SOLO tus preguntas frecuentes.
Si es rutina, responde. Si toca reembolsos, quejas, temas legales o no está en las preguntas frecuentes, deja un borrador para que lo revise una persona.

**3 · Registra y avisa**
Guarda cada conversación en Google Sheets. Si es una venta o algo urgente, avisa en Slack y guarda el contacto en Airtable.

![Flujo en el lienzo de n8n](screenshot.es.webp)

Importa `workflow.es.json` en n8n: **Workflows > Import from file**.
