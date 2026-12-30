# Contributing

Thanks for your interest in CGC-PMS. The project is currently maintained by a single maintainer, so response times may vary.

## Local setup

Read the [quick-start guide](docs/standards/01-快速开始.md) for prerequisites (JDK 21, Node.js 20+, pnpm 11.x, and Docker Compose v2). On Windows, configure `deploy/.env` from `deploy/.env.example` and run `scripts\start-dev.bat` from the repository root. See the [English README](README.en.md#local-addresses) for local service addresses.

## Changes and pull requests

- Follow [AGENTS.md](AGENTS.md) for scope, authorization, workspace safety, and verification rules. Keep changes focused and preserve unrelated work.
- Create a topic branch for your change. Do not push directly to `master`.
- Include the purpose, scope, risks or rollback considerations, and verification results in the pull request description. The repository's [PR template](.github/pull_request_template.md) lists the CI evidence expected before a pull request is ready for review.
- Enable the versioned Git hooks with `git config core.hooksPath .githooks`. If a change affects instructions in a README or operations manual, include the corresponding documentation update in the same pull request.

## Checks

Run the backend tests from `backend/`.

```bash
./mvnw test -Djasypt.encryptor.password=dev-jasypt-key
```

Run the frontend checks from `frontend-admin-v2/`.

```bash
pnpm install
pnpm lint:check
pnpm test:unit
pnpm type-check
pnpm build
```

On Windows, use `mvnw.cmd` and quote the Maven `-D` argument in PowerShell. See the [testing guide](docs/standards/09-测试规范.md) for full verification and the [CI/PR gate](.agents/skills/cgc-pms-ci-gate-triage/SKILL.md) for the required same-commit checks before a non-draft PR.
