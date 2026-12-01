# devops-ci-app

Учебное Flask-приложение для практической работы №10.
Автор: Иванов Владислав Даниилович, ЭФБО-05-24.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

Публикация образа выполняется только из `main`. В Pull Request выполняются проверки без push.

- health endpoint: `/health`;
- образ: `ghcr.io/vladislave2006/devops-ci-app`;
- основной workflow: `.github/workflows/ci.yml`.
