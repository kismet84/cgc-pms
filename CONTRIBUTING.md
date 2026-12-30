# Contributing

Thanks for your interest in CGC-PMS. The project is currently maintained by a single maintainer, so response times may vary.

## Local setup

Read the [quick-start guide](docs/standards/01-快速开始.md) for prerequisites (JDK 21, Node.js 20+, pnpm 11.x, and Docker Compose v2). For the documented Windows setup, copy `deploy/.env.example` to `deploy/.env` and run `scripts\start-dev.bat` from the repository root. The [English README](README.en.md) lists local service addresses.

## Changes and pull requests

- Follow [AGENTS.md](AGENTS.md) for scope, authorization, workspace safety, and verification rules. Keep changes focused and preserve unrelated work.
- Create a topic branch for your change. Do not push directly to `master`.
- Include the purpose, scope, risks or rollback considerations, and verification results in the pull request description. The repository's [PR template](.github/pull_request_template.md) lists the CI evidence expected before a pull request is ready for review.
- Run the versioned Git hooks with `git config core.hooksPath .githooks` before committing or pushing. Changes to a README or operations manual belong in the same delivery scope.

## Checks

From `backend/`, run the backend tests:

```bash
./mvnw test -Djasypt.encryptor.password=dev-jasypt-key
```

From `frontend-admin-v2/`, run the frontend checks:

```bash
pnpm install
pnpm lint:check
pnpm test:unit
pnpm type-check
pnpm build
```

On Windows, use `mvnw.cmd` and quote the Maven `-D` argument in PowerShell. See the [testing guide](docs/standards/09-测试规范.md) for full verification and the [CI/PR gate](.agents/skills/cgc-pms-ci-gate-triage/SKILL.md) for the required same-commit checks before a non-draft PR.
