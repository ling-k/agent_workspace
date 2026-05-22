# Agent Instructions

## Principle: self-contained

Everything the project needs lives in the repo: `.venv/`, `node_modules/`, and lockfiles. A fresh clone + `uv sync` + `npm install` should be enough to run anything. Don't lean on globally-installed tools or the host's interpreter. If a rule below ever blocks legitimate work, relax it — but default to keeping things inside the project.

# Python (uv)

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

## Rules

- Always use `.venv` via `uv run` — do not invoke system/global Python.
- Do not `pip install` directly; use `uv add` so `uv.lock` stays in sync.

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

Use `npx <tool>` for ad-hoc invocations of tools not wrapped in a script (e.g. `npx tsx scratch.ts`). For anything you'll use repeatedly, add it to `devDependencies` first — then `npx` resolves it locally instead of downloading on the fly. Don't assume a global binary is on `PATH`.

## Rules

- All tooling lives in `node_modules/`; invoke via `npm run` or `npx`.
- Prefer local scope — rely only on `node` + `npm` from the host.
- Pin Node version with `.nvmrc` or `engines` if the project is version-sensitive.
