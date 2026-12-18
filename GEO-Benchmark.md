# GEO Benchmark

**Stage 4F.1 — COMPLETED.** Утверждённый протокол хранится в репозитории и связывает запросы, платформы, статус наблюдения и правила расчёта. [PR #70](https://github.com/autoalexai-sketch/bruclean-service/pull/70) · [Методика](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-methodology.md) · [Формулы](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-metrics.json)

**Stage 4F.2 GEO Pilot — COMPLETED WITH LIMITATIONS.** Методическое ревью ChatGPT: PASS WITH LIMITATIONS — GEO PILOT ACCEPTED (12.12.2026). Принято 12 наблюдений на 4 платформах из 5, Microsoft Copilot — только диагностика. Прогоны не объединяются, GEO Score не считается. Пропущенные и исключённые наблюдения не считаются отрицательным результатом. [Итоговая приёмка](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-pilot-acceptance.md) · [PR #71](https://github.com/autoalexai-sketch/bruclean-service/pull/71), merge [247b546](https://github.com/autoalexai-sketch/bruclean-service/commit/247b546dbae13b9cc92ab0aec5fddcf98872eecc) · [Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68)

На контрольной точке до итоговой приёмки предстояло сверить первичные материалы, дословность Perplexity Q01, режим ChatGPT Search, нейтральность сессий и полноту источников. Google AI Mode и диагностика локальной и органической выдачи учитываются отдельно. Исходные материалы хранятся в закрытом рабочем пространстве.

**Full GEO Benchmark — сбор завершён по AI-Exchange, QC и приёмка ожидаются.** Поправка A1 сократила план до 90 ячеек. В журнале указаны ChatGPT Search 30/30, Gemini 29/30 и отдельный пострелизный блок Google AI Overviews Q03–Q30. Сохранять отдельные версии production и не объединять блоки до проверки T-017. [Протокол и поправка A1](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-operational-protocol.md) · [AI-Task-Queue](AI%E2%80%90Task%E2%80%90Queue)

**Исторический статус до начала сбора:** **Full Benchmark — APPROVED WITH CORRECTIONS / NOT STARTED** (методическое ревью ChatGPT, 12.12.2026). Утверждён протокол v1.1. Расписание: 150 ячеек в двух окнах по 75 (Q01–Q15, Q16–Q30), порядок платформ циклически сдвигается. Ждём согласования окон и аккаунта для Copilot. [Протокол v1.1](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-operational-protocol.md) · [Расписание](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-schedule-v1.csv) · [PR #80](https://github.com/autoalexai-sketch/bruclean-service/pull/80) [План](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/stage-4f-execution-plan.md)

**Google Maps / Local SEO — WAITING FOR GOOGLE SUPPORT** по контрольной точке владельца. Направление ведётся параллельно. [Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68)

**Ревью оригиналов пилота 4F.2, 11.12.2026.** Владелец загрузил в приватный архив 20 оригинальных скриншотов от 10.12. Контрольные суммы SHA-256 сошлись для всех 20/20. Оригиналы есть только для 6 из 15 наблюдений: ChatGPT ×3 и Google AI Overviews ×3. Для Gemini, Perplexity и Copilot оригиналов нет.

| Наблюдения | Предлагаемый вердикт | Причина |
| --- | --- | --- |
| Google AI Overviews Q01, Q05, Q09 | принять с ограничением | Дословный запрос, блок AI виден. Язык интерфейса не pl, состояние входа неизвестно |
| ChatGPT Q01, Q05, Q09 | не принимать | Рядом с чатом был открыт сайт компании, это контекст проекта и нарушение нейтральной сессии. Режим Search не подтверждён |
| Gemini, Perplexity, Copilot × 3 | не принимать | Оригиналов нет |

По принятым наблюдениям Google AI Overviews: Q09 — BruClean Service нет, есть партнёрский Bruclean. Q05 — бренда нет. Q01 — компания и сайт определены верно, среди источников есть и bruclean.pl. Попутные находки для 4F.4: в выдаче Q01 карточка каталога Localo с названием «BruClean Servise» на поддомене luxeclean. Цена DroneWash «od 12 zł/m²» в источниках Q09 — первоисточник подозрения о чужой цене. Вердикты одобрены владельцем 11.12.2026: принято 3 из 15, исключено 12. Исходные записи сохранены. Детали — в приватном архиве: `geo-benchmark/results/pilot-v1-evidence-index.md`.

**pilot-v1b — перезапуск 12 ячеек, 11.12.2026.** Это отдельный прогон: с pilot-v1 не объединяется, GEO Score не считается. Запросы дословные, на польском. Регион PL. Новая нейтральная сессия на платформу. Записан первый пригодный ответ.

- ChatGPT Search: сессия без входа.
- Perplexity: без входа запрос заблокирован. Одна техническая повторная попытка через Incognito.
- Gemini: временный чат.

Скриншоты есть для 9 наблюдений.

| Платформа | Q09 | Q05 | Q01 |
| --- | --- | --- | --- |
| ChatGPT Search | первые, ссылка | бренда нет | верно, ссылка |
| Perplexity | первые, ссылка на услугу | сайт только в источниках | верно; источники смешаны с bruclean.pl и br-clean.ch |
| Gemini | бренда нет | бренда нет | без поиска, сайт не определён |

Небрендовые запросы (n=6): упоминание 2, рекомендация 2, цитирование 3, прямая ссылка 2. Брендовые (n=3): упоминание 3, верная сущность и сайт 2.

Gemini во временном чате не показывает BruClean по Q09, хотя в более ранней проверке вне протокола компания была первой. Различия между результатами могут быть связаны с персонализацией, аккаунтом, режимом поиска, временем и вариативностью генеративных ответов. Причинная связь не установлена.

Microsoft Copilot ×3 — **отклонено (решение ChatGPT, вариант A, 11.12.2026)**: подлинность подтверждена скриншотами, SHA-256 записаны, но нейтральность и независимость сессий не подтверждены. Из метрик исключено, сохранено как диагностика. Перепроверка — отдельный прогон pilot-v1b-copilot (только Copilot × Q09/Q05/Q01). Владелец вводит запросы и проходит CAPTCHA, Claude фиксирует доказательства. Остальные 9 наблюдений не повторяются. Автоматическую отправку заблокировала проверка CAPTCHA. Владелец ввёл запросы сам и передал текст ответов, затем 3 скриншота той же беседы: они совпадают с текстом, но аккаунт, режим временного чата и время на них не видны. Аккаунт принадлежит связанному предприятию.  По тексту: Q09 — пятое место из шести, Q05 — сайт только в источниках, Q01 — верно. Формулировка «z certyfikatami IRATA» поддерживается сайтом: там «z udziałem certyfikowanych alpinistów przemysłowych IRATA». Исправлено 12.12.2026.

Гипотеза, не факт: неполный индекс Bing (12/21) может ограничивать видимость в Copilot.

Доказательства хранятся в приватном архиве: `private/geo-evidence/pilot-v1b/` (манифест, SHA256SUMS, 40 файлов), реестр — `geo-benchmark/runs/pilot-v1b.csv`. Полный benchmark не начат. [PR #71](https://github.com/autoalexai-sketch/bruclean-service/pull/71)

**pilot-v1b-copilot и закрытие Copilot, 11.12.2026.** Без входа Copilot не отвечает (20:48 UTC, platform_unavailable). Около 20:58–21:00 UTC владелец задал три вопроса в окне инкогнито под личным аккаунтом Microsoft. Q09 — BruClean не упомянут, Q05 — бренда нет, Q01 — верно. Условие ChatGPT для приёмки — каждый вопрос в новом чате — не выполнено: все три вопроса заданы в одном чате. **Решение владельца: Copilot для 4F.2 закрыт, повторов нет**, все наблюдения Copilot — только диагностика.

**Итоговая приёмка 4F.2 — принята (PASS WITH LIMITATIONS, 12.12.2026).** Принято 12 наблюдений на 4 платформах из 5: pilot-v1 — 3 (Google AI Overviews), pilot-v1b — 9 (ChatGPT, Perplexity, Gemini). Прогоны не объединяются, GEO Score не считается. [Итоговая приёмка](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-pilot-acceptance.md) · [PR #71](https://github.com/autoalexai-sketch/bruclean-service/pull/71)

**Готовность полного benchmark, 12.12.2026.** 30 запросов и шаблон на 150 строк готовы. Протокол запуска с учётом пилота подготовлен.
- Copilot: только с входом, новый чат на каждый запрос, скриншот с адресом чата.
- Perplexity: с аккаунтом.
- Google AI Mode и Local Pack измеряются отдельно.
- Скриншот без сведений о сессии не подтверждает нейтральность.

Пять уточнений для методики v1.1 — предложение, ждёт решения. Методика v1 задним числом не меняется. Полный benchmark — NOT STARTED. [Протокол](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-operational-protocol.md)


## Историческая запись — Full baseline v1, окно 1 (12.12.2026, вечер)

- Окно 1 (Q01–Q15) стартовало ~19:40 UTC, прод `1b736b6`.
- **Поправка A1 (решение владельца):** Perplexity исключён (без входа блок после 3 запросов); Google AI Overviews — отдельный блок 13.12 утром (CAPTCHA после 3 запросов, CAPTCHA не решаем).
- Baseline: ChatGPT Search, Gemini, Google AIO — 90 наблюдений.

| Платформа | Q01–Q15 |
|---|---|
| ChatGPT Search | 15/15 valid |
| Gemini | 14 valid, Q13 техсбой |
| Google AIO | Q01 valid, Q02 нет AIO, Q03 CAPTCHA → блок 13.12 |

Протокол: `content/geo-benchmark-operational-protocol.md` (PR #83). Доказательства — только в приватном архиве.
