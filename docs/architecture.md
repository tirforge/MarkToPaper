# Architecture

```
┌──────────────────────────── browser ────────────────────────────┐
│  React UI (src/App.tsx, 78k single-page component)              │
│    ├─ question input → conversion state → markdown document     │
│    ├─ react-markdown + remark-gfm + remark-math + rehype-katex  │
│    ├─ Mermaid diagram rendering                                 │
│    ├─ browser PDF export (html2pdf.js)                          │
│    └─ Application Memory (browser-side conversion history)      │
└──────────────┬──────────────────────────────┬───────────────────┘
               │ geminiService.ts             │ POST /api/pdf
               ▼                              ▼
      Google Gemini API              Express server (server.ts)
      (@google/genai)                ├─ GET  /api/health
                                     ├─ POST /api/pdf  (md-to-pdf + KaTeX CSS)
                                     └─ static serving (frontend / *)

flow: questions → Gemini (batched) → markdown (+$math$, ```mermaid)
      → React preview → PDF (client or server)
```

## Frontend (`src/`)

- `src/App.tsx` — the whole UI: input, generation progress, rendered
  document, themes, history ("Application Memory"), export actions.
- `src/main.tsx` — React entry; `src/index.css` — global styles.
- `src/lib/utils.ts` — small shared helpers.

## AI layer (`src/services/geminiService.ts`)

Three exported operations:

- `generateContent(...)` — the main conversion. Long papers are split by an
  internal `runInBatches` helper so one request doesn't exceed model limits.
- `generateScholarThoughts(...)` — drafts the reasoning/approach before the
  final solved output (the "scholar" pass).
- `checkAiStatus(...)` — probes the configured key(s) and reports whether
  generation will work, surfacing key/quota problems early.

Key handling: the primary `GEMINI_API_KEY` is tried first;
`GEMINI_API_KEY_FALLBACK` (when set) is the fallback. Keys stay in
`.env.local` via Vite env loading — never commit them.

## Server (`server.ts` → `server.js`)

Express on port **3000** (fixed in code):

- `GET /api/health` — liveness probe.
- `POST /api/pdf` — markdown (+ optional `theme`) → PDF. Uses `marked` with
  the KaTeX extension and `md-to-pdf`; the HTML template inlines Inter /
  Playfair Display / JetBrains Mono + KaTeX CSS and supports a dark theme.
  JSON body limit is 50 MB; missing markdown → 400.
- In production `server.js` (esbuild bundle) serves the Vite `dist/` build;
  the catch-all route returns the SPA entry.

`npm run dev` runs the same server from TypeScript via `tsx`.

## Rendering pipeline

Answers come back as markdown. The UI renders with `react-markdown`,
`remark-gfm` (tables/tasks), `remark-math` + `rehype-katex` (math), and
`rehype-raw` for embedded HTML. Mermaid fences are rendered as diagrams by
the client. The server PDF path re-renders the same markdown server-side
with `marked` + KaTeX so prints match the preview.

## `experiments/`

Dev scratch space (kept, not deleted): API probe scripts
(`test-api.ts`, `test-api2.ts`), mermaid/math PDF experiments, sample PDFs,
and the old AI Studio `metadata.json`. Nothing in the app imports from here.
