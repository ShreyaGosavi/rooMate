# Contributing to RooMate

## Setup

Follow [docs/local-setup.md](docs/local-setup.md) to run RooMate locally. Use the Node version in `.nvmrc`.

## Branches

- `main`: stable, production-ready code
- `dev`: integration branch; all work merges here first
- Create work branches from `dev` using a prefix: `feature/`, `fix/`, `docs/`, `chore/`, `ci/`

Flow: `feature/*` → PR into `dev` → PR into `main`

## Commits

Commits follow [Conventional Commits](https://www.conventionalcommits.org/) and are checked automatically by commitlint.

```
<type>(<optional scope>): <description>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

Examples:

- `feat(listing): add AI search endpoint`
- `fix(auth): remove JWT fallback secret`

## Before Opening a PR

```bash
npm run format:check
npm run lint
```

Run the tests of the service you changed with `npm test` inside its folder.

## Pull Requests

- Fill in the PR template
- Keep each PR focused on one change
- CI (format, lint and tests) must pass before merging
