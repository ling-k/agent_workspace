# Agent Instructions

## Principle: self-contained

**Language toolchains and packages** live in the repo: `.venv/`, `node_modules/`, and lockfiles. A fresh clone + `uv sync` and/or `npm install` should bring the project up. Don't rely on Python packages or Node CLIs installed on the host.

**System utilities** (e.g. `ffmpeg`, `git`, `pandoc`, `psql`, `aws`/`gcloud`) are expected to live on the host. If the project starts depending on one, document it in this file alongside its install command (`brew install ...`, `apt install ...`).

A project may use only Python, only Node, or both — follow whichever section(s) apply based on the files present (`pyproject.toml`, `package.json`). If a rule below ever blocks legitimate work, relax it.

# Python (uv)

## First-time setup

From the repo root:

```bash
uv sync
```

This creates `.venv/` and installs all dependencies from `pyproject.toml` / `uv.lock`.

## Daily development

- **Run code**: `uv run python ...` — script: `uv run python path/to/file.py`, module: `uv run python -m ....`
- **Run tests**: `uv run pytest`
- **Add a dependency**: `uv add <pkg>` (use `--dev` for dev-only) — or edit `pyproject.toml` directly, then `uv sync`. Both update `uv.lock` and install into `.venv`.
- **Sync after pulling**: `uv sync`

# Node / TypeScript

## First-time setup

```bash
npm install   # or: npm ci   (for clean, lockfile-exact install)
```

Installs everything into local `node_modules/`. Avoid `npm install -g` for project tooling — add it as a `devDependency` instead so it's reproducible.

## Daily development

Prefer `npm run <script>` when `package.json` defines one — it's the canonical entry point and may set env vars, flags, etc.

- **Dev server**: `npm run dev`
- **Build**: `npm run build`
- **Test**: `npm test` (or `npm run test`)
- **Lint / typecheck**: `npm run lint`, `npm run typecheck`
- **Add a dependency**: `npm install <pkg>` (use `--save-dev` for dev-only)

Use `npx <tool>` for ad-hoc invocations of tools not wrapped in a script (e.g. `npx tsx scratch.ts`). For repeated use, add it to `devDependencies` so `npx` resolves it locally instead of downloading on the fly.
