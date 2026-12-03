[English](#en) · [Español](#es)

<a id="en"></a>
## Lead research from their website
Turns a list of companies into sales-ready profiles: what they do, who they serve and how to reach them.

### You need
- A Google Sheet with the columns `website`, `summary`, `phone`, `email`, `status`, `enriched_at`
- A Firecrawl API key and an OpenAI API key

### Set it up in 3 steps
1. Connect Google Sheets, Firecrawl and OpenAI.
2. In **Get leads**, **Save summary** and **Mark as unreachable**, pick your sheet.
3. Set your niche in **Settings** and test with 3 rows.

### Improvements over the original
- Never reprocesses researched rows (`status` column).
- Dead sites are marked instead of retried forever.
- Niche and language are settings, not hard-coded text.
- Automatic retries and a text cap to keep costs in check.

### How it works

**1 · Start**
Run it by hand or every morning. In **Settings**, set the niche and the summary language.

**2 · Pending leads**
Reads your sheet and keeps only rows with a website and no status yet, so no lead is processed twice.

**3 · Research one by one**
Firecrawl reads the site and AI summarizes what they do. Phone and email only if they appear on the page. If the site fails, the row is marked `unreachable` and the flow moves on.

![Workflow on the n8n canvas](screenshot.en.webp)

Import `workflow.en.json` in n8n: **Workflows > Import from file**.

_Original idea by **Nick Saraev**, founder of LeftClick. Workflow improved and documented by Felipe._

---

<a id="es"></a>
## Investigación de leads desde su sitio web
Convierte una lista de empresas en fichas listas para vender: qué hacen, a quién atienden y cómo contactarlas.

### Necesitas
- Una hoja de Google Sheets con las columnas `website`, `summary`, `phone`, `email`, `status`, `enriched_at`
- Una clave de Firecrawl y una de OpenAI

### Configúralo en 3 pasos
1. Conecta Google Sheets, Firecrawl y OpenAI.
2. En **Get leads**, **Save summary** y **Mark as unreachable** elige tu hoja.
3. Ajusta el nicho en **Settings** y prueba con 3 filas.

### Mejoras sobre la versión original
- No reprocesa filas ya investigadas (columna `status`).
- Los sitios caídos quedan marcados en vez de reintentarse para siempre.
- Nicho e idioma configurables, sin texto fijo de un sector.
- Reintentos automáticos y límite de texto para controlar el costo.

### Cómo funciona

**1 · Arranque**
Corre a mano o cada mañana. En **Settings** defines el nicho y el idioma del resumen.

**2 · Leads pendientes**
Lee tu hoja y toma solo las filas con sitio web y sin estado. Así nunca procesa dos veces el mismo lead.

**3 · Investigación uno por uno**
Firecrawl lee el sitio y la IA resume qué hacen. Teléfono y correo solo si aparecen en la página. Si el sitio no carga, la fila queda como `unreachable` y sigue con el siguiente.

![Flujo en el lienzo de n8n](screenshot.es.webp)

Importa `workflow.es.json` en n8n: **Workflows > Import from file**.

_Idea original de **Nick Saraev**, fundador de LeftClick. Flujo mejorado y documentado por Felipe._
