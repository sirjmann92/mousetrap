# Contributing to MouseTrap

Contributions are welcome. [`AGENTS.md`](AGENTS.md) holds the working
guidelines for this repository — project layout, backend and frontend
conventions, validation commands, testing expectations, and what to include
when handing a change off for review. It applies to human and AI contributors
alike.

Before opening a pull request, run the checks that match what you changed:

```bash
./scripts/lint.sh   # Linting, formatting, types, shipped frontend dependency audit.
./scripts/test.sh   # Backend pytest plus development Playwright E2E.
```

---

## Local Development

Use the local development commands when changing the Python backend or React frontend.

```bash
# Requires Python 3.13+, Node.js 24.18.0+, and npm 11.16.0+.
./scripts/setup.sh

# Start both the FastAPI backend and Vite frontend with live reload
npm run dev
```

The setup helper creates or reuses `.venv`, installs the Python `dev` dependency group, installs the prek Git hook, validates the Node.js version, validates the npm version, and installs the frontend dependencies exactly as pinned in `frontend/package-lock.json`.

Run linting, formatting, type, and frontend dependency-security checks:

```bash
./scripts/lint.sh
```

Some hooks apply safe fixes and formatting changes. Review any modified files before committing.

For routine dependency maintenance:

```bash
./scripts/update-dependencies.sh
./scripts/lint.sh
```

The dependency helper updates available prek hooks and frontend dependency declarations within their existing version constraints. It keeps the exact Biome package pin and configuration schema aligned, then selects the newest published stable Biome prek tag in the same major version that is no newer than the npm package. It then normalizes the frontend lockfile, applies compatible security remediations, performs a clean frontend install, and runs dependency consistency and security checks. It requires npm 11.16.0 or newer so the frontend's install-script policy is enforced. It also upgrades and checks `.venv` when it exists, or skips that step when local Python setup has not been run. Review generated configuration and lockfile changes before committing.

Open the Vite URL printed by npm, normally `http://localhost:5173`. The backend runs on `http://localhost:39842`.

The `npm run dev` command uses `scripts/start-backend.sh`. That helper defaults local configuration, sessions, notifications, proxies, port-monitor state, and the SQLite event log to the repository's ignored `config/` directory. An explicit `CONFIG_DIR` or per-file path override takes precedence and can direct data anywhere, including production's `/config`; check overrides before running local commands.

- Use `npm run backend` when only the FastAPI service is needed.
- Set `CONFIG_DIR` to use a different local data directory.
- Set `VITE_BACKEND_PORT` when changing the backend port for `npm run dev`, so Vite and Uvicorn stay aligned. For example:

  ```bash
  VITE_BACKEND_PORT=39843 npm run dev
  ```

### Run the Test Suites

Install the backend and frontend dependencies, including Chromium, once:

```bash
./scripts/setup.sh
```

Then run the complete backend and frontend test gate with one command:

```bash
./scripts/test.sh
```

The script runs the full backend pytest suite, then starts isolated Vite and FastAPI development servers for the Playwright suite using a temporary configuration directory. It reports backend and frontend line and branch coverage separately.

To add the production-image smoke test, or run only that test:

```bash
./scripts/test.sh --full
./scripts/test.sh --container
```

The container test requires a running Docker daemon. It builds the production image, mounts temporary configuration, verifies persistence across a restart, runs the tagged Playwright scenario, captures failure diagnostics, and cleans up its container and image.

Detailed reports are written to:

- `coverage/backend/html/index.html` for backend pytest coverage.
- `coverage/frontend/index.html` for frontend Playwright E2E coverage.
- `coverage/backend/coverage.xml` and `coverage/frontend/lcov.info` for external
  reporting tools.

The GitHub Actions test workflow uses the same container harness and runs separate backend, development Playwright, Docker smoke, and coverage-summary jobs. It uploads the backend and frontend reports as separate artifacts and will post the coverage to the PR.

---

## Release Versioning

Releases are cut on demand by the maintainer: merging to `main` publishes
nothing. When a release is cut, the version is a patch bump by default. To
request a larger bump, include `#minor` (new feature) or `#major` (breaking
change) as a standalone word in a commit message — the maintainer confirms or
adjusts this when merging. Only commit messages are scanned, so mentioning the
keywords in a file such as this one has no effect. See
[Releases and Versioning](AGENTS.md#releases-and-versioning) for the full rules.
