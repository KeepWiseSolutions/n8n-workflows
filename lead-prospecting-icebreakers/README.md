[English](#en) · [Español](#es)

<a id="en"></a>
## Lead prospecting with personalized icebreakers
From a Google search to a lead list with contact details and a custom opening line for each one.

### You need
- Apify, Firecrawl and OpenAI accounts
- A Google Sheet with these headers: `title`, `url`, `description`, `search_query`, `fetched_at`, `summary`, `icebreaker`, `contact_firstName`, `contact_lastName`, `contact_email`, `contact_phone`, `contact_address`, `facebook`, `instagram`, `x`, `linkedin`, `tiktok`

### Set it up in 3 steps
1. Connect Apify, Firecrawl, OpenAI and Google Sheets.
2. In **Add to lead sheet**, pick your sheet.
3. Adjust **Settings** and run with 5 leads to check the tone.

### Improvements over the original
- Search, country, language and offer are settings.
- Filters directories and duplicates before spending credits.
- The AI never invents data or makes false claims about you.
- Fixed a bug in the X/Twitter column that broke the expression.

Handle the data under your local privacy laws and review every message before sending it.

### How it works

**1 · What you look for**
In **Settings**, write the search, the country, how many leads you want and what you offer.

**2 · Find businesses**
Apify returns the Google results. The code drops directories, social networks and duplicates.

**3 · Profile + opening line**
Reads each site and AI builds the contact profile plus a first email line based on something real about the business. It all lands in your sheet for review before you write.

![Workflow on the n8n canvas](screenshot.en.webp)

Import `workflow.en.json` in n8n: **Workflows > Import from file**.

_Original idea by **Nick Saraev**, founder of LeftClick. Workflow improved and documented by Felipe._

---

<a id="es"></a>
## Prospección con icebreakers personalizados
De una búsqueda en Google a una lista de leads con datos de contacto y una frase de apertura propia para cada uno.

### Necesitas
- Cuentas de Apify, Firecrawl y OpenAI
- Una hoja de Google Sheets con estos encabezados: `title`, `url`, `description`, `search_query`, `fetched_at`, `summary`, `icebreaker`, `contact_firstName`, `contact_lastName`, `contact_email`, `contact_phone`, `contact_address`, `facebook`, `instagram`, `x`, `linkedin`, `tiktok`

### Configúralo en 3 pasos
1. Conecta Apify, Firecrawl, OpenAI y Google Sheets.
2. En **Add to lead sheet** elige tu hoja.
3. Ajusta **Settings** y corre con 5 leads para revisar el tono.

### Mejoras sobre la versión original
- Búsqueda, país, idioma y oferta configurables.
- Filtra directorios y repetidos antes de gastar créditos.
- La IA no inventa datos ni dice cosas falsas sobre ti.
- Corregido un error en la columna de X/Twitter que rompía la expresión.

Usa los datos según la ley de protección de datos de tu país y revisa cada mensaje antes de enviarlo.

### Cómo funciona

**1 · Qué buscas**
En **Settings** escribes la búsqueda, el país, cuántos leads quieres y qué ofreces.

**2 · Encuentra negocios**
Apify trae los resultados de Google. El código descarta directorios, redes sociales y repetidos.

**3 · Ficha + frase de apertura**
Lee cada sitio y la IA arma la ficha de contacto y una primera línea de correo basada en algo real del negocio. Todo queda en tu hoja para revisarlo antes de escribir.

![Flujo en el lienzo de n8n](screenshot.es.webp)

Importa `workflow.es.json` en n8n: **Workflows > Import from file**.

_Idea original de **Nick Saraev**, fundador de LeftClick. Flujo mejorado y documentado por Felipe._
