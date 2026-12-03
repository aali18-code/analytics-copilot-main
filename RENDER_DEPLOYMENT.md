# Render backend setup

The production backend is `analytics-copilot-api-frankfurt` in Render's
Frankfurt region: `https://analytics-copilot-api-frankfurt.onrender.com`.
It is a directly created service, so its Render Dashboard settings are the
live configuration. `render.yaml` records the matching service settings for a
future Blueprint setup; changing that file alone does not change the live
service. The service installs `requirements-backend.txt` (which omits
Streamlit) and starts one Uvicorn worker. The one-worker setting matters:
chat sessions, login tokens, and KPI snapshots are kept in that process's
memory. `.python-version` selects Python 3.14.

The Blueprint assumes `analytics-copilot-main` is the root of the Git
repository connected to Render. If you publish a parent directory instead,
move `render.yaml` to that repository root and set the service's `rootDir` to
`analytics-copilot-main`.

When creating the Blueprint, provide these environment variables in Render:

| Variable | Purpose |
| --- | --- |
| `POC_ACCESS_PASSWORD` | Shared demo password, at least 12 characters |
| `FRONTEND_ORIGINS` | Exact Vercel frontend origin, such as `https://your-site.vercel.app`; use commas for more than one |
| `LLM_MODELS` | Ordered `provider:model` list for the AI engine |
| `GEMINI_API_KEY` | Gemini key if using Gemini; add another provider's `*_API_KEY` in Render if needed |

Optional Langfuse monitoring requires `LANGFUSE_PUBLIC_KEY`,
`LANGFUSE_SECRET_KEY`, and the corresponding `LANGFUSE_BASE_URL` (or
`LANGFUSE_HOST`) in Render's environment.
Do not put passwords or API keys in Git or in Vercel's `VITE_` variables.

The frontend's production `VITE_API_BASE_URL` is the Frankfurt origin above.
Check `/api/health`, sign in from the Vercel frontend, then exercise the real
workbook upload, fixed and generated dashboards, Ask AI, and report download
after each deployment. These checks passed with the three demo workbooks on
3 December 2026; future deployments still need their own smoke check.

Render Free has 512 MB RAM and sleeps after 15 minutes without requests. It
can take about a minute to wake. A sleep, restart, or redeploy clears all
uploaded data, login tokens, chat sessions, and KPI snapshots, as agreed for
this POC. Upload the demo files again after switching backend origins and
load them shortly before a presentation.

