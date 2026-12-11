# API reference

Base URL (local): `http://localhost:3000` — the Express server in
`server.ts` (production: bundled `server.js`). JSON request bodies are
accepted up to **50 MB** (`express.json({ limit: '50mb' })`).

## `GET /api/health`

Liveness probe.

**200 response**

```json
{ "status": "ok", "time": "2026-12-11T10:00:00.000Z" }
```

## `POST /api/pdf`

Render a markdown document to PDF server-side (`md-to-pdf`), with KaTeX
math typesetting and light/dark themes. Fonts and KaTeX CSS are loaded
from CDNs at render time, so the server needs internet access.

**Request body** (`application/json`)

| field | type | required | description |
|---|---|---|---|
| `markdown` | string | **yes** | document in markdown; `$...$` / `$$...$$` render as KaTeX math |
| `theme` | string | no | `"dark"` for a dark page background; anything else = light/white |

```bash
curl -X POST http://localhost:3000/api/pdf \
  -H 'Content-Type: application/json' \
  -d '{"markdown":"# Solutions\n\n$E = mc^2$","theme":"dark"}' \
  --output answer.pdf
```

**Responses**

| status | meaning |
|---|---|
| `200` | `application/pdf` binary stream |
| `400` | `{ "error": "Markdown content is required" }` — `markdown` missing/empty |
| `500` | rendering failed (e.g. Puppeteer/Chromium unavailable — ensure `npm install` completed) |

**Notes**

- Print styles force a white background in `@media print` even for the dark
  theme, so paper copies stay readable.
- The same markdown the UI previews can be posted here directly.

## Gemini (client-side, not HTTP API)

Generation happens in the browser via `src/services/geminiService.ts`
(`@google/genai` SDK): `generateContent` (batched), `generateScholarThoughts`,
and `checkAiStatus`. Keys come from `.env.local` — see
[configuration.md](configuration.md).
