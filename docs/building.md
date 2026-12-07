# Building from source

Tally is a FastAPI backend and a React frontend. To run both from a checkout:

```bash
cd backend && python -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
DATA_DIR=./data .venv/bin/uvicorn app.main:app --reload --port 8080   # API
cd frontend && npm install && npm run dev                             # UI on :5173
cd backend && .venv/bin/python -m pytest -q                           # tests
cd frontend && npm run check:design && npx tsc --noEmit && npm run build
```

To build the container image instead, run `docker build -t tally .` at the root of the repository, or uncomment
`build: .` in [`docker-compose.yml`](../docker-compose.yml) in place of `image`.
