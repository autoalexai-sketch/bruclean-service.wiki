# Documentation & Knowledge Management Policy

**Version 1.0 · Effective 2026-12-10 · Owner-approved mandatory project rule.** Applies to all developers and AI agents. GitHub Wiki is the permanent central knowledge base for BRUCLEAN — AI-Ready Website 2027.

## Приёмка внедрения — 11.12.2026

**Documentation & Knowledge Management Policy v1.0 — COMPLETED AND ENFORCED.** Корневой AGENTS.md принят через squash merge. Обязательное обновление Wiki включено в Definition of Done всех этапов. [PR #72](https://github.com/autoalexai-sketch/bruclean-service/pull/72) · [AGENTS.md](https://github.com/autoalexai-sketch/bruclean-service/blob/8168d3e05937d65fce1b533ed0a5a039cc1eb6c2/AGENTS.md)

- Новый SHA main — `8168d3e05937d65fce1b533ed0a5a039cc1eb6c2`. Единственный изменённый файл — AGENTS.md. Предрелизный CI успешен. [CI](https://github.com/autoalexai-sketch/bruclean-service/actions/runs/48666962782)
- GitHub Pages deployment `8456762330` успешен для нового SHA. На публичном сайте 57 HTML-страниц и 11 рабочих файлов совпали побайтно с baseline `13115c8` при стандартной проверке TLS. Запросы к `/AGENTS.md`, `/AGENTS.html`, `/AGENTS` и `/AGENTS/` вернули 404. [GitHub Pages](https://github.com/autoalexai-sketch/bruclean-service/actions/runs/48668549828)
- Все 11 страниц Wiki и переходы по общей навигации проверены публично. Stage 4F.2 остаётся PARTIAL — EVIDENCE VERIFICATION REQUIRED. Full GEO Benchmark не начат, Stage 9 — PAUSED. [Сверенный Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68)

## Распределение ролей — 11.12.2026

| Участник | Роль |
| --- | --- |
| Владелец | стратегия и контроль |
| ChatGPT | стратегия, SEO/GEO/AEO, независимое ревью, контроль методики |
| Claude | практическое исполнение: код, тесты, PR, деплой |
| GitHub Wiki | центральная база знаний |
| Obsidian | внутренний дневник |
| Roadmap #68 | единый план управления |
| Windows AI-Workspace | первичные доказательства и приватные архивы |

## Что документировать

Документируйте значимые работы, исследования, проверки, аудиты, эксперименты, результаты, ошибки, ограничения, технические и стратегические решения. Зафиксируйте положительные и отрицательные результаты, неудачные попытки и причины отказа от подхода. Укажите дату, статус, источники и открытый вопрос. При недостатке данных укажите, чего именно не хватает.

## Как синхронизировать

| Источник | Роль |
| --- | --- |
| Wiki | Короткие сводки, решения, ограничения и ссылки на первичные материалы. |
| [Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68) | Текущие этапы, условия приёмки, зависимости, открытые вопросы и следующий шаг. |
| [Репозиторий](https://github.com/autoalexai-sketch/bruclean-service) | Утверждённые методики и первичные технические материалы. PR фиксируют состав и приёмку изменений. Issues фиксируют задачи и дефекты. |
| [Decision Log](Decision-Timeline) и [Project Changelog](https://github.com/autoalexai-sketch/bruclean-service/blob/main/DEVLOG.md) | Decision Log фиксирует решения и основания. Changelog и Git фиксируют изменения и даты. |
| Corporate AI-Workspace | Операционные материалы и защищённый корпоративный архив Windows. В Wiki допустим только публичный индекс. |

После значимой работы сверяйте относящиеся к ней записи этих источников. В Wiki давайте краткий контекст, затем ссылку на первичный документ. Различайте черновой результат, релиз, подтверждённое наблюдение и приёмку.

## Definition of Done

Этап получает **COMPLETED** после выполнения работы, успешных проверок, документирования результатов, обновления Roadmap и Wiki, определения следующего действия. Если критерий не выполнен, укажите конкретный блокер и оставьте приёмку открытой. Сопровождающий этапа сверяет ссылки и статусы.

## Формат отчёта после каждой значимой задачи

1. **Wiki pages created**
2. **Wiki pages updated**
3. **Wiki URLs**
4. **Roadmap updated**
5. **Documentation status**
6. **Outstanding issues**
7. **Next action**

Для неприменимых пунктов укажите, что соответствующих изменений не было, или назовите блокер. [Порядок обновления](Wiki-Maintenance)

## Конфиденциальность и ретроспектива

В публичной Wiki и публичных материалах запрещены пароли и ключи, внутренние идентификаторы аккаунтов, персональные данные клиентов, частная переписка, конфиденциальные финансовые сведения и исходные доказательства с личными данными. Храните их в защищённом корпоративном архиве Windows. Новые публичные записи сверяйте с подтверждёнными источниками.

Подтверждённые исторические знания и пробелы учтены в [Historical Documentation Audit](Historical-Documentation-Audit). Внедрение этой политики не затрагивает production или инфраструктуру. Stage 9 остаётся **PAUSED — DEFERRED UNTIL WEBSITE COMPLETION**. [Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68)
