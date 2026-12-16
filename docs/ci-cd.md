# CI

One GitHub Actions workflow lives in `.github/workflows/`:

| Workflow | File | Runs on | What it does |
|---|---|---|---|
| **CI** | `ci.yml` | Every pull request, every push to `main`, manual run | Lints, tests and builds every part of the repo. Deploys nothing and needs no secrets. |

There is no deploy workflow. It was removed when the Google Cloud project was deleted; deploying is `scripts/deploy.sh`, run by hand (see the root `README.md`).

## CI (`ci.yml`)

Four jobs run in parallel. Any one failing fails the check on the PR.

### `backend`: Backend (ruff + pytest)

Runs in `backend/`.

1. **Check out** the repo.
2. **Set up uv** with Python 3.12 and a dependency cache keyed on `uv.lock`.
3. **`uv sync --locked`** installs the exact versions in `uv.lock`. Fails if `pyproject.toml` changed without `uv lock` being re-run.
4. **`uv run ruff check`** lints. Problems show up as annotations on the PR's changed lines.
5. **`uv run pytest`** runs `backend/tests/`. The tests need no cloud keys: Granite, Speech to Text, Firestore and BigQuery are replaced or switched off.

### `frontend`: Frontend (oxlint + build)

Runs in `frontend/`.

1. **Check out** the repo.
2. **Set up Node 22** with an npm cache keyed on `package-lock.json`.
3. **`npm ci`** installs the exact versions in `package-lock.json`. Fails if the lockfile is out of sync with `package.json`. CI and the Dockerfile use Node 22, which ships npm 10. npm 10 also wants Linux-only optional packages (`@emnapi/*`) in the lockfile, and a newer npm on Windows can leave them out. After changing dependencies, refresh the lockfile with `npx npm@10 install --package-lock-only` in `frontend/` and commit it.
4. **`npm run lint`** runs oxlint.
5. **`npm run build`** type-checks with `tsc -b` and builds with Vite. A type error fails here.

### `terraform`: Terraform (fmt + validate)

Runs in `infra/`. Needs no cloud credentials and touches no cloud resources.

1. **Check out** the repo.
2. **Set up Terraform.**
3. **`terraform fmt -check`** fails if any `.tf` file is not formatted. Fix it with `terraform fmt -recursive infra`.
4. **`terraform init -backend=false`** downloads the Google provider without touching any state.
5. **`terraform validate`** checks the configuration for syntax and type errors.

### `image`: Docker image (build + smoke test)

Runs at the repo root.

1. **Check out** the repo.
2. **Set up Docker Buildx.**
3. **Build the image** from `Dockerfile` for `linux/amd64`, the platform Cloud Run runs. Layers are cached in the GitHub Actions cache.
4. **Run the container** and check that `/api/health` returns `"status":"ok"` and that `/` serves the built React page. The build also generates the synthetic `trips.csv` inside the image. This catches a broken Dockerfile or a frontend that did not get copied into the image.
5. **Print the container logs**, even when an earlier step failed, so a crash on startup is visible.

## Protecting `main` (optional)

Settings → Branches → add a rule for `main` that requires the CI checks (`Backend (ruff + pytest)`, `Frontend (oxlint + build)`, `Terraform (fmt + validate)`, `Docker image (build + smoke test)`) to pass before merging.

## Secrets

`ci.yml` uses no secrets and has read-only access to the repo contents (`permissions: contents: read`), so it works on pull requests from forks. The old `GCP_SA_KEY` secret and `GCP_PROJECT_ID` variable belonged to the deploy workflow and the deleted project; remove them from the repo settings.
