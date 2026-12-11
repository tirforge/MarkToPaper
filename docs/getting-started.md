# Getting started

## Prerequisites

- **Node.js 18+** (the production bundle targets Node 18)
- npm (comes with Node)
- A **Google Gemini API key** — create one at
  [Google AI Studio](https://aistudio.google.com/apikey)
- Internet access at runtime: Gemini calls are remote, and server-side PDF
  generation loads fonts/KaTeX CSS from CDNs

## Install

```bash
git clone https://github.com/tirforge/MarkToPaper.git
cd MarkToPaper
npm install
```

`npm install` also installs Puppeteer (devDependency) used by `md-to-pdf`
for server-side PDF rendering — its Chromium download happens at install
time, so the first install can take a few minutes.

## Configure

```bash
cp .env.example .env.local
```

Then edit `.env.local`:

| variable | required | purpose |
|---|---|---|
| `GEMINI_API_KEY` | **yes** | primary Gemini key; without it, generation and status checks fail |
| `GEMINI_API_KEY_FALLBACK` | no | second key the client falls back to on failure/quota |
| `APP_URL` | no | public URL of your deployment (metadata/linking) |

See [configuration.md](configuration.md) for where each value is consumed.
Never commit `.env.local` — it is gitignored (`.env*` except `.env.example`).

## Run (development)

```bash
npm run dev
```

This starts `server.ts` under `tsx` (Express, port **3000**) which serves the
app. Open <http://localhost:3000>.

Sanity-check the server:

```bash
curl http://localhost:3000/api/health
# {"status":"ok","time":"..."}
```

## Run (production)

```bash
npm run build   # vite build → dist/, esbuild bundles server.ts → server.js
npm start       # node server.js  (port 3000)
```

Deploy the repo with Node 18+ available, run `npm install`, set the env
vars, then `npm run build && npm start`. Server-side PDF export works if
Puppeteer's Chromium was installed during `npm install`.

## First conversion

1. Open the app → **New Conversion**.
2. Paste/load the question paper text.
3. Generate answers (batched automatically for long papers).
4. Review the rendered document — math and Mermaid blocks render inline.
5. Export: browser PDF export, or the server's `POST /api/pdf` export.
   Past conversions live under **Application Memory**.
