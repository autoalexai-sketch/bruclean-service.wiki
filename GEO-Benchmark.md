# GEO Benchmark

**Stage 4F.1 — COMPLETED.** Утверждённый протокол хранится в репозитории и связывает запросы, платформы, статус наблюдения и правила расчёта. [PR #70](https://github.com/autoalexai-sketch/bruclean-service/pull/70) · [Методика](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-methodology.md) · [Формулы](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-benchmark-metrics.json)

**Stage 4F.2 Pilot — Collection COMPLETED; acceptance PARTIAL — EVIDENCE VERIFICATION REQUIRED.** Контрольная точка 10.12.2026. Сбор отчётов завершён. Официальные показатели видимости не рассчитаны. [Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68) · [Документация пилота, Draft PR #71](https://github.com/autoalexai-sketch/bruclean-service/pull/71)

Для приёмки нужно сверить первичные материалы, дословность Perplexity Q01, режим ChatGPT Search, нейтральность сессий и полноту источников. Google AI Mode и диагностика локальной и органической выдачи учитываются отдельно. Исходные материалы хранятся в закрытом рабочем пространстве.

**Full Benchmark — PENDING PILOT ACCEPTANCE.** Подэтапы 4F.3–4F.5 ожидают утверждённого набора результатов. [План](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/stage-4f-execution-plan.md)

**Google Maps / Local SEO — WAITING FOR GOOGLE SUPPORT** по контрольной точке владельца. Направление ведётся параллельно. [Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68)

**Ревью оригиналов пилота 4F.2, 11.12.2026.** Владелец загрузил в приватный архив 20 оригинальных скриншотов от 10.12. Контрольные суммы SHA-256 сошлись для всех 20/20. Оригиналы есть только для 6 из 15 наблюдений: ChatGPT ×3 и Google AI Overviews ×3. Для Gemini, Perplexity и Copilot оригиналов нет.

| Наблюдения | Предлагаемый вердикт | Причина |
| --- | --- | --- |
| Google AI Overviews Q01, Q05, Q09 | принять с ограничением | Дословный запрос, блок AI виден. Язык интерфейса не pl, состояние входа неизвестно |
| ChatGPT Q01, Q05, Q09 | не принимать | Рядом с чатом был открыт сайт компании, это контекст проекта и нарушение нейтральной сессии. Режим Search не подтверждён |
| Gemini, Perplexity, Copilot × 3 | не принимать | Оригиналов нет |

По принятым наблюдениям Google AI Overviews: Q09 — BruClean Service нет, есть партнёрский Bruclean. Q05 — бренда нет. Q01 — компания и сайт определены верно, среди источников есть и bruclean.pl. Попутные находки для 4F.4: в выдаче Q01 карточка каталога Localo с названием «BruClean Servise» на поддомене luxeclean. Цена DroneWash «od 12 zł/m²» в источниках Q09 — первоисточник подозрения о чужой цене. Вердикты ждут согласия владельца. 12 ячеек предлагается провести заново отдельным прогоном pilot-v1b, исходные результаты не подменяются. Детали — в приватном архиве: `geo-benchmark/results/pilot-v1-evidence-index.md`.
