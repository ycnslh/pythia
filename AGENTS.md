# PYTHIA

Use English for code, comments, commits and documentation. See `CLAUDE.md`
for the event flow. Keep backend models in Pydantic and I/O asynchronous.
Source plugins under `backend/sources/` must raise on failure so the scheduler
can back off. Sanitize untrusted event text before evaluation, enforce JSON
responses and derive the category server-side. Configure sources and models
through `sources.yaml` and environment settings.

Use functional React components and CSS modules. Share one connection via
`useWebSocket.js`. Keep `/display` noninteractive, animate only in
`PythiaCircle.jsx` and avoid replaying history on reconnect.

## Local checks

- In `backend/` with an activated Python 3.11 virtual environment, run
  `python -m pip install -r requirements-dev.txt`, `ruff check .` and
  `pytest tests/ -v --tb=short`.
- In `frontend/` with Node 20 as in CI, run `npm ci`, `npm run lint`,
  `npm test -- --run` and `npm run build`.

Mock sources and LLM calls. Use temporary state and keep secrets and real
events out of fixtures. Keep this unauthenticated service on a trusted network.
Get approval before live polling, model requests, deployment or merging to main.
Pushes limited to Markdown or docs/ skip the workflow on main. Pull requests
still run checks. Mixed changes can deploy after the checks pass.
