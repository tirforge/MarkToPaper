# Configuration

Copy `.env.example` to `.env.local` (gitignored) and fill in values:

```bash
cp .env.example .env.local
```

| variable | required | used by | notes |
|---|---|---|---|
| `GEMINI_API_KEY` | **yes** | `src/services/geminiService.ts` | Primary Google Gemini key. Get one at [Google AI Studio](https://aistudio.google.com/apikey). Without it, generation fails and `checkAiStatus` reports the problem. |
| `GEMINI_API_KEY_FALLBACK` | no | `src/services/geminiService.ts` | Second key tried when the primary errors or hits quota. Recommended for long/batch papers. |
| `APP_URL` | no | app metadata/linking | Public URL of your deployment, e.g. `https://marktopaper.example.com`. |

## Fixed (not configurable via env)

| setting | value | where |
|---|---|---|
| Server port | `3000` | hardcoded `const PORT = 3000` in `server.ts` — edit there to change |
| JSON body limit | `50mb` | `express.json()` in `server.ts` |
| Dev runner | `tsx server.ts` | `npm run dev` |
| Prod bundle target | Node 18 ESM | `npm run build` (esbuild) |

## Key safety

- `.env.local` is gitignored (`.gitignore` has `.env*` with `!.env.example`).
- Never paste keys into issues, screenshots, or committed files.
- Rotating keys: replace the value in `.env.local` (and your host's env
  settings when deployed), restart the app — no rebuild needed for dev;
  production builds that inlined Vite env vars need a rebuild.
