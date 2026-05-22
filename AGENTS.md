# Agent Instructions

# Python (uv)

## First-time setup

Install `uv` if missing:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then from the repo root:

```bash
uv sync
```

This creates `.venv/` and installs all dependencies from `pyproject.toml` / `uv.lock`.

## Daily development

- **Run Python**: `uv run python ...` (never the global `python`)
- **Run a script**: `uv run python path/to/script.py`
- **Run tests**: `uv run pytest`
- **Add a dependency**: `uv add <package>`
- **Add a dev dependency**: `uv add --dev <package>`
- **Sync after pulling**: `uv sync`

## Rules

- Always use `.venv` via `uv run` — do not invoke system/global Python.
- Do not `pip install` directly; use `uv add` so `uv.lock` stays in sync.

# Node / TypeScript

## First-time setup

```bash
npm install   # or: npm ci   (for clean, lockfile-exact install)
```

Installs everything into local `node_modules/`. Never `npm install -g`.

## Daily development

Prefer `npm run <script>` when `package.json` defines one — it's the canonical entry point and may set env vars, flags, etc.

- **Dev server**: `npm run dev`
- **Build**: `npm run build`
- **Test**: `npm test` (or `npm run test`)
- **Lint / typecheck**: `npm run lint`, `npm run typecheck`
- **Add a dependency**: `npm install <pkg>` (use `--save-dev` for dev-only)

Use `npx <tool>` only for ad-hoc invocations of tools **not** wrapped in a script (e.g. `npx tsx scratch.ts`, `npx prisma migrate dev`). Never assume a global binary is on `PATH`.

## Rules

- Self-contained: all tooling lives in `node_modules/` and is invoked via `npx` or `npm run`.
- Prefer local scope — no global installs, no relying on the host's Node toolchain beyond `node` + `npm` themselves.
- Commit both `package.json` and `package-lock.json`.
- Pin Node version with `.nvmrc` or `engines` in `package.json` if the project is sensitive to it.
