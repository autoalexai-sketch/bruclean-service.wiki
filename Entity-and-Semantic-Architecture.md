# Entity and Semantic Architecture

Этапы 4A–4D завершены по Roadmap. Критерии и доказательства остаются в первичных документах. [Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68)

| Этап | Решение | Источник |
| --- | --- | --- |
| 4A — аудит | Для дальнейшей работы использован исходный аудит. Утверждённые запросы сохранены в реестре. | [Реестр из Stage 4A](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-queries.md) |
| 4B — точность утверждений | Коммерческие утверждения ведутся с источником и статусом подтверждения. | [PR #63](https://github.com/autoalexai-sketch/bruclean-service/pull/63) · [Реестр утверждений](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/commercial-claims-registry.md) |
| 4C — сущности и структурированные данные | Проверка идентичности организации, исполнителя и сайта опирается на согласованные идентификаторы и граф сущностей. | [PR #64](https://github.com/autoalexai-sketch/bruclean-service/pull/64) · [Аудит сущностей](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/company-entity-audit.md) |
| 4D — семантическая архитектура | Тематические кластеры, маршруты и внутренняя перелинковка документированы и проверены. | [PR #65](https://github.com/autoalexai-sketch/bruclean-service/pull/65) · [Карта](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/semantic-content-map.json) · [Проверка полноты](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/stage-4d-completeness-review.md) |

Текущий риск смешения идентичностей в ответах AI вынесен в пилот. Факты, отзывы и деловые предложения отдельных предприятий проверяются по своим источникам. [GEO Benchmark](GEO-Benchmark)

## Расследование смешения сущностей и точность утверждений ИИ (4F.4, 12.12.2026)

Предварительно, только чтение. Профиль Google не менялся: WAITING FOR GOOGLE SUPPORT.

- **Карта сущностей.** BruClean Service Sp. z o.o. (brucleanservice.pl) и BRUCLEAN Sp. z o.o. (bruclean.pl, партнёр) — разные компании, связь только через учредителя. LuxeClean учтён отдельно. bruclean.com.pl (Варшава) и br-clean.ch (Швейцария) — похожие названия, связь не подтверждена. [Карта](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-entity-relationship-map.md)
- **Доказанные ошибки:**
  - Gemini без поиска не выбирает официальный сайт;
  - Localo «BruClean Servise».
- **Потенциальное смешение:** у Perplexity в источниках bruclean.pl и br-clean.ch; у Bing «BruClean» = bruclean.pl (диагностика).
- **Переноса чужих отзывов или услуг на BruClean Service в принятых наблюдениях нет.**
- **Адрес.** С 07.12 сайт не публикует улицу (Stage 4C), а карточка Google и Localo показывают Marii Jaremy 9. Решение — после ответа Google Support.
- **Утверждения ИИ:** проверено 23.
  - В принятых наблюдениях противоречий с сайтом нет.
  - Цена DroneWash 12 zł/m² сайту противоречит, но ошибочная атрибуция не доказана.
  - Сертификация IRATA на уровне компании сайту противоречит. Поддерживается только участие сертифицированных специалистов.
  - [Аудит утверждений](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-commercial-claims-audit.md)
- Без 301, без cross-domain sameAs, отзывы не объединяются. Рекомендации — в [backlog Stage 5](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/stage-5-backlog-preliminary.md).
