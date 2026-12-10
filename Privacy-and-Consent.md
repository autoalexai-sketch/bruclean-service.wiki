# Privacy and Consent

Stage 4E.0 завершён после слияния P0 hotfix. Первоисточник по правилам согласия и проверкам — репозиторий проекта. [PR #67](https://github.com/autoalexai-sketch/bruclean-service/pull/67) · [Архитектура](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/consent-architecture.md) · [Матрица тестов](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/consent-test-matrix.md)

- Проверки учитывают отдельные состояния отказа, согласия и отзыва. Регрессии отслеживаются браузерными сценариями, включая работу без JavaScript.
- Отключённые опциональные интеграции остаются отключёнными. Согласие и подключение корпоративной аналитики — отдельные аспекты релизного контроля.
- Форма и чат проверялись с перехватом запросов и тестовыми ответами. Эта проверка подтверждает поведение интерфейса при заданных ответах. [Приёмка 4E.2](https://github.com/autoalexai-sketch/bruclean-service/issues/68)

Корпоративные интеграции и отдельная проверка обработки заявок остаются в Roadmap. Конфигурации аккаунтов и внутренние материалы здесь не хранятся. [Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68)
