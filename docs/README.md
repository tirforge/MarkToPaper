# MarkToPaper documentation

MarkToPaper (STEM Exam Reconstructor) converts a raw question paper into a
formatted, solved answer document using Google Gemini, with KaTeX math,
Mermaid diagrams, and PDF export.

| page | contents |
|---|---|
| [getting-started.md](getting-started.md) | prerequisites, install, env setup, first run, production build |
| [architecture.md](architecture.md) | how the pieces fit: React UI, Gemini service, Express server, PDF paths |
| [api.md](api.md) | HTTP endpoints (`/api/health`, `/api/pdf`) with request/response shapes |
| [configuration.md](configuration.md) | every environment variable and where it is used |
| [development.md](development.md) | scripts, project layout, the `experiments/` folder, type-checking |

New here? Read [getting-started.md](getting-started.md), then
[architecture.md](architecture.md).
