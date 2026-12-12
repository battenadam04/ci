# CI

Shared GitHub Actions pipeline for app repositories owned by [battenadam04](https://github.com/battenadam04).

App repos do not copy the checks. Each one keeps a short caller that runs [`ci.yml`](.github/workflows/ci.yml) from `main`. A change on `main` here is the change every caller runs next. This repository calls the workflow by relative path, so a pull request tests the workflow in that pull request.

## What runs

On every push to `main` or `master`, and on every pull request:

- **Secrets.** [gitleaks](https://github.com/gitleaks/gitleaks) 8.30.1 scans the full git history. Logs are redacted. The job also fails if a secret env file is tracked (`.env`, `.env.local`, `.env.development`, `.env.production`, `.env.test`, and their `.local` variants). `.env.example`, `.env.sample`, and `.env.template` are allowed. Content hashes, public Solana mint addresses, and those env paths in older commits are allowlisted in [`.github/gitleaks.toml`](.github/gitleaks.toml). A tracked env file still fails the filename check.
- **Node.** Installs from `pnpm-lock.yaml`, `yarn.lock`, or `package-lock.json` with a frozen lockfile, on Node 22. `package.json` without a lockfile fails the job. Then it runs `typecheck` when that script exists, otherwise `tsc --noEmit` when TypeScript is installed, then `lint`, `test`, and `build` when those scripts exist.
- **Python.** Installs root `requirements.txt` when it exists, otherwise the root `pyproject.toml`. It uses `.python-version` when that file exists, otherwise Python 3.12, and runs pytest when a test suite is present.
- **Dependency audit.** `npm audit`, `pnpm audit`, `yarn audit`, or `pip-audit` reports high-severity findings and does not fail the workflow.

Only the root manifest is used. A nested app is included when a root script runs it.

The workflow token can read repository contents. The secret scan and the install job each stop after 20 minutes. Callers cancel an older run when a newer commit is pushed to the same branch.

## Add it to a repo

Copy [`examples/ci.yml`](examples/ci.yml) to `.github/workflows/ci.yml`.

If the repo already has a workflow named CI, copy that file to `.github/workflows/standards.yml` and set `name: Standards` so the checks stay distinct. Leave the existing workflow in place.

Private repos on a free personal account cannot use GitHub code scanning, secret-scanning push protection, or the dependency-review action. Those are not part of this pipeline.

`js-xlsx`, `Art-Gallery`, and `templates` are outside this pipeline. `js-xlsx` is an upstream library fork, `Art-Gallery` is a PHP site, and `templates` has no root project.
