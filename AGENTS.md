# AGENTS.md

## Cursor Cloud specific instructions

### Architecture Overview
Second Me is a 2-service app: Flask backend (port 8002) + Next.js frontend (port 3000). SQLite and ChromaDB are embedded (file-based, no external servers needed). llama.cpp is only needed for LLM inference (not for basic backend/frontend dev).

### Starting Services

**Backend (Flask):**
```bash
source .venv/bin/activate
export PYTHONPATH=/workspace:$PYTHONPATH
set -a && source .env && set +a
export BASE_DIR=.
export FLASK_APP=lpm_kernel/app.py
export FLASK_ENV=development
python -m flask run --host=0.0.0.0 --port=8002
```

**Frontend (Next.js):**
```bash
cd lpm_frontend
npm run dev
```
Frontend needs a `.env` file in `lpm_frontend/` with:
```
HOST_ADDRESS=http://127.0.0.1
LOCAL_APP_PORT=8002
```

### Database Initialization
Before first backend start, initialize SQLite:
```bash
mkdir -p data/sqlite data/chroma_db
sqlite3 data/sqlite/lpm.db < docker/sqlite/init.sql
```
Then run migrations: `python scripts/run_migrations.py`
Then init ChromaDB: `python docker/app/init_chroma.py`

### Linting & Testing
- Backend lint: `poetry run ruff check lpm_kernel/`
- Backend format: `poetry run ruff format lpm_kernel/`
- Frontend lint: `cd lpm_frontend && npx eslint --quiet --ext .js,.jsx,.ts,.tsx src`
- Tests: No root `tests/` directory exists; some test files under `lpm_kernel/L2/gguf-py/tests/`

### Key Gotchas
- The `dependencies/` directory (graphrag tarball, llama.cpp.zip) is not in the git repo. Install graphrag from PyPI: `pip install graphrag==1.2.0` inside the poetry venv.
- `python3-dev` system package is required for building `chroma-hnswlib` (needed by chromadb).
- The `python` command must exist (symlink to `python3` if needed): `sudo ln -sf $(which python3) /usr/local/bin/python`
- Poetry should be configured with `poetry config virtualenvs.in-project true` so the venv lives at `.venv/`.
- ChromaDB telemetry errors (`capture() takes 1 positional argument...`) are harmless and can be ignored.
- The existing lint errors (275 ruff warnings, 12 ESLint errors) are pre-existing in the codebase.
