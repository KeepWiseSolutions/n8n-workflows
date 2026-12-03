[English](#en) · [Español](#es)

<a id="en"></a>
## Weekly campaign report with AI
A short, clear report for your client every Monday, with verified numbers and a person who approves it before it goes out.

### You need
- Google Sheets with a **Campaigns** tab: `Week`, `Campaign`, `Spend`, `Clicks`, `Leads` (exported from Google Ads, Meta or whatever platform you use)
- A Claude API key in the `ANTHROPIC_API_KEY` environment variable
- Slack and Trello

### Set it up in 4 steps
1. Connect Google Sheets, Slack and Trello.
2. In **Client config**, enter the client name, report language and Trello list ID.
3. Pick the data sheet and the Slack channel.
4. Run it once by hand, review the draft, then activate it.

### How it works

**1 · Data and math**
Every Monday it reads the campaign sheet and computes the weekly changes in code: spend, leads and cost per lead.
**AI never does the math.**

**2 · Draft and quality check**
Claude writes the report in plain language. A second call checks that every number in the draft exists in the data.

**3 · A person decides**
If QA passes, the draft goes to Slack with a Trello card to review and send it.
If it fails, only an alert goes out: nothing reaches the client unreviewed.

![Workflow on the n8n canvas](screenshot.en.webp)

Import `workflow.en.json` in n8n: **Workflows > Import from file**.

---

<a id="es"></a>
## Informe semanal de campañas con IA
Un informe corto y claro para tu cliente cada lunes, con cifras verificadas y una persona que lo aprueba antes de enviarlo.

### Necesitas
- Google Sheets con una hoja **Campaigns**: `Week`, `Campaign`, `Spend`, `Clicks`, `Leads` (exportada de Google Ads, Meta o la plataforma que uses)
- Una clave de la API de Claude como variable de entorno `ANTHROPIC_API_KEY`
- Slack y Trello

### Configúralo en 4 pasos
1. Conecta Google Sheets, Slack y Trello.
2. En **Client config** pon el nombre del cliente, el idioma del informe y el ID de la lista de Trello.
3. Elige la hoja de datos y el canal de Slack.
4. Ejecútalo una vez a mano, revisa el borrador y actívalo.

### Cómo funciona

**1 · Datos y cálculos**
Cada lunes lee la hoja de campañas y calcula en código los cambios de la semana: inversión, leads y costo por lead.
**La IA nunca hace cuentas.**

**2 · Borrador y control de calidad**
Claude redacta el informe en lenguaje simple. Una segunda llamada revisa que cada número del borrador exista en los datos.

**3 · Decide una persona**
Si pasa el control, el borrador llega a Slack con una tarjeta en Trello para revisarlo y enviarlo.
Si falla, solo llega una alerta: nada sale al cliente sin revisión.

![Flujo en el lienzo de n8n](screenshot.es.webp)

Importa `workflow.es.json` en n8n: **Workflows > Import from file**.
