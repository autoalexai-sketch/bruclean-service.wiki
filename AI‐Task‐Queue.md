# AI-Task-Queue — состояние и очередь задач

Протокол: **Autonomous AI Collaboration Protocol v1.0** + поправки владельца 13.12 (`content/collaboration-protocol.md`, PR #86). Журнал обмена: [[AI-Exchange]].
Статусы: READY · IN_PROGRESS · REVIEW · APPROVED · IMPLEMENTING · PUBLISHED · VERIFIED · COMPLETED · BLOCKED. Историю не перезаписываем: статус меняем, старое значение — в колонке «История».

## CURRENT-STATE (13.12.2026 00:40)

- Production: `1b736b6` (GEO baseline). Сайт заморожен до конца окна 2 замера (13.12 ~09:15).
- GEO Benchmark `stage-4f2-baseline-v1`: окно 1 собрано (ChatGPT 15/15, Gemini 14/15, Google AIO Q01–Q02). Perplexity исключён.
- Чат-бот: работает с 12.12 23:40 (claude-sonnet-5-5), автопроверка 07:17.
- GA4: на сайте нет. Заявки с сайта: 0 с 07.10 (форма и чат исправны).

## TASK-QUEUE

| ID | P | Задача | Исполнитель | Статус | Зависит от | Доказательство / критерий | Следующий шаг |
|---|---|---|---|---|---|---|---|
| T-001 | P0 | Чат-бот: модель + цены + часы + автопроверка | Claude | VERIFIED | — | Живой ответ 200, цены 10–20/15–40, 7:00–20:00 | — |
| T-002 | P2 | GEO Benchmark окно 2 (Q16–Q30) | Claude | READY | — | 30 наблюдений, SHA256SUMS | 13.12 08:30 |
| T-003 | P2 | GEO Benchmark блок Google AIO (Q03–Q30) | Claude | READY | T-002 | Записи + статусы, CAPTCHA не решаем | после T-002 |
| T-004 | P1 | Водостоки: блок «Od czego zależy zakres prac?» + FAQ (PR #84) | Claude | REVIEW | T-002 | ChatGPT APPROVED, CI, production | ревью ChatGPT |
| T-005 | P1 | Калькулятор: фасады/крыши отдельно (PR #85) | Claude | REVIEW | T-002 | то же | ревью ChatGPT |
| T-006 | P1 | Видео без неподтверждённых цифр (PR #36) | Claude | REVIEW | T-002 | то же | ревью ChatGPT |
| T-007 | P1 | Фото Bieżanów-Prokocim → слайдер (PR #35 переделать) | Claude | READY | — | check-realizacje OK | 13.12 |
| T-008 | P1 | Индексация: Search Console (sitemap, запрос индексации ключевых страниц) | Claude | READY | T-004…T-006 | Запросы отправлены | после релиза |
| T-009 | P1 | Bing Webmaster Tools + IndexNow | Claude | READY | — | Сайт подтверждён, sitemap принят | 13.12 |
| T-010 | P1 | GA4 G-51PNVH2740 через согласие + события generate_lead / click_phone / click_whatsapp | Claude | READY | T-002 | 0 запросов без согласия; события в Realtime | PR + ревью |
| T-011 | P2 | Контент по пробелам замера (Q01–Q15) | ChatGPT → Claude | READY | T-002 | Список пробелов с критерием | ChatGPT: анализ |
| T-012 | P1 | Google Sites luxeclean-pl: убрать связку с bruclean.pl, e-mail, ссылки webwave.dev | Владелец | BLOCKED | ЖДЁТ ВЛАДЕЛЬЦА | Текст правок готов | напоминание 13.12 12:00 |
| T-013 | P1 | Search Console: анализ запросов/страниц окт–дек | Claude | READY | — | Таблица находок → задачи | 13.12 |
| T-014 | P0 | Протокол v1.0 + Wiki-канал (PR #86) | Claude | REVIEW | — | ChatGPT APPROVED | ревью ChatGPT |

## IMPROVEMENT-BACKLOG

- Отзывы Google: шаблон готов, ссылка «Poproś o opinię» — ЖДЁТ ВЛАДЕЛЬЦА (после ответа Google Support по GBP).
- Meta Lead Ads → проверить подключение к серверу заявок (0 заявок с 07.10).
- G-BNDQVY39R1: после возврата доступа — история посещений; затем удалить `analytics.txt`.
- pkt.pl, Oferteo, Fixly, Localo — данные компании (владелец).
