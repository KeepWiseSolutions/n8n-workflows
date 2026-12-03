# n8n workflows by Keewi

[English](#english) · [Español](#español)

![Lead capture workflow](lead-capture-gohighlevel/screenshot.en.webp)

## English

Ready-to-import n8n workflows I have built for clients and as proofs of concept. Every workflow is documented step by step with notes on the canvas, cleaned of client data and credentials, and comes in English and Spanish.

I design each automation as a project, with the judgment of a PMP® certified project manager: clear scope, risks planned for, and priority on what brings the business the most value.

| Workflow | Tools |
|---|---|
| [Lead capture to GoHighLevel without duplicates](lead-capture-gohighlevel/) | Webhook, GoHighLevel, Slack |
| [AI email triage and replies, with human review](ai-email-triage/) | Gmail, OpenAI, Google Sheets, Slack, Airtable |
| [WhatsApp shifts and appointments: reminders and AI replies](whatsapp-shifts/) | WhatsApp Cloud API, Google Sheets, OpenAI |
| [Weekly campaign report with AI, QA and human review](weekly-report-ai-qa/) | Google Sheets, Claude, Slack, Trello |
| [AI sales proposal in Google Slides](ai-proposal-slides/) \* | Form, OpenAI, Google Drive, Google Slides |
| [Lead research from their website](lead-website-research/) \* | Google Sheets, Firecrawl, OpenAI |
| [Lead prospecting with personalized icebreakers](lead-prospecting-icebreakers/) \* | Apify, Firecrawl, OpenAI, Google Sheets |
| [Client onboarding with ClickUp](client-onboarding-clickup/) \* | Cal.com, ClickUp, Slack, Gmail |

\* Original idea by **Nick Saraev**, founder of LeftClick. I improved, fixed and documented them. Each folder lists what changed.

Apify and Firecrawl are verified community nodes: on self-hosted n8n, install them from **Settings > Community nodes**.

### How to use them
1. Download `workflow.en.json` (or `workflow.es.json`) from the workflow folder.
2. In n8n, go to **Workflows > Import from file**.
3. Follow the purple note on the canvas: it lists what you need and the setup steps.
4. Connect your own credentials. None are included.

### Want it running in your business?
I am Felipe, founder of Keewi. I help independent professionals and small businesses with brand, offer, lead generation and AI automation. Reach me at [keewisol.com](https://keewisol.com).

## Español

Flujos de n8n listos para importar, que he creado para clientes y como pruebas de concepto. Cada flujo viene documentado paso a paso con notas dentro del lienzo, sin datos de clientes ni credenciales, en español y en inglés.

Diseño cada automatización como un proyecto, con criterio de gerente de proyectos certificado PMP®: alcance claro, riesgos previstos y prioridad en lo que más valor le aporta al negocio.

| Flujo | Herramientas |
|---|---|
| [Captura de leads en GoHighLevel sin duplicados](lead-capture-gohighlevel/README.md#es) | Webhook, GoHighLevel, Slack |
| [Correo clasificado y respondido con IA, con revisión humana](ai-email-triage/README.md#es) | Gmail, OpenAI, Google Sheets, Slack, Airtable |
| [Turnos y citas por WhatsApp: recordatorios y respuestas con IA](whatsapp-shifts/README.md#es) | WhatsApp Cloud API, Google Sheets, OpenAI |
| [Informe semanal de campañas con IA, QA y revisión humana](weekly-report-ai-qa/README.md#es) | Google Sheets, Claude, Slack, Trello |
| [Propuesta comercial con IA en Google Slides](ai-proposal-slides/README.md#es) \* | Form, OpenAI, Google Drive, Google Slides |
| [Investigación de leads desde su sitio web](lead-website-research/README.md#es) \* | Google Sheets, Firecrawl, OpenAI |
| [Prospección con icebreakers personalizados](lead-prospecting-icebreakers/README.md#es) \* | Apify, Firecrawl, OpenAI, Google Sheets |
| [Onboarding de clientes con ClickUp](client-onboarding-clickup/README.md#es) \* | Cal.com, ClickUp, Slack, Gmail |

\* Idea original de **Nick Saraev**, fundador de LeftClick. Yo los mejoré, corregí y documenté. Cada carpeta explica qué cambió.

Apify y Firecrawl son nodos verificados de la comunidad: en n8n autoalojado se instalan desde **Settings > Community nodes**.

### Cómo usarlos
1. Descarga `workflow.es.json` (o `workflow.en.json`) desde la carpeta del flujo.
2. En n8n, entra a **Workflows > Import from file**.
3. Sigue la nota morada del lienzo: dice qué necesitas y cómo configurarlo.
4. Conecta tus propias credenciales. Ninguno las incluye.

### ¿Lo quieres funcionando en tu negocio?
Soy Felipe, fundador de Keewi. Ayudo a profesionales independientes y PYMES con su marca, su oferta, la captación de clientes y la automatización con IA. Escríbeme desde [keewisol.com](https://keewisol.com).
