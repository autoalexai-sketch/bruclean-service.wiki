# AI-Task-Queue — состояние и очередь задач

Протокол: **Autonomous AI Collaboration Protocol v1.0** + поправки владельца 13.12 (`content/collaboration-protocol.md`, PR #86). Журнал обмена: [[AI-Exchange]].
Статусы: READY · IN_PROGRESS · REVIEW · APPROVED · IMPLEMENTING · PUBLISHED · VERIFIED · COMPLETED · BLOCKED. Историю не перезаписываем: статус меняем, старое значение — в колонке «История».

## CURRENT-STATE (13.12.2026 09:25 UTC)

- Production: `69a8b38` (Pages 07:54Z): #84 водостоки, #85 калькулятор, #36 видео.
- GEO Benchmark: сбор завершён (ACCEPTANCE PENDING).
- Слиты 13.12: #87 (T-011), #88 (T-007), #89 (T-015), #90 (T-010 GA4). Production main c59dfa0.
- GSC: 33 клика / 4,5 тыс. показов / CTR 0,7 % / поз. 12,8 за 23.09–11.12.

## TASK-QUEUE

| ID | P | Задача | Исполнитель | Статус | Зависит от | Доказательство / критерий | Следующий шаг |
|---|---|---|---|---|---|---|---|
| T-001 | P0 | Чат-бот: модель + цены + часы + автопроверка | Claude | VERIFIED | — | Живой ответ 200, цены 10–20/15–40, 7:00–20:00 | — |
| T-002 | P2 | GEO Benchmark окно 2 (Q16–Q30) | Claude | COMPLETED | — | 30/30 + 29/30 (Q13 error) | кодирование + QC |
| T-003 | P2 | GEO Benchmark блок Google AIO (Q03–Q30) | Claude | COMPLETED | T-002 | Q03–Q30 28/28 на SHA 69a8b38 (отдельный блок) | — |
| T-004 | P1 | Водостоки: блок «Od czego zależy zakres prac?» + FAQ (PR #84) | Claude | VERIFIED | T-002 | #84 → 69a8b38, smoke OK | — |
| T-005 | P1 | Калькулятор: фасады/крыши отдельно (PR #85) | Claude | VERIFIED | T-002 | #85 → 69a8b38, smoke OK | — |
| T-006 | P1 | Видео без неподтверждённых цифр (PR #36) | Claude | VERIFIED | T-002 | #36 → 69a8b38, smoke OK | — |
| T-007 | P1 | Фото Bieżanów-Prokocim → слайдер (PR #35 переделать) | Claude | PUBLISHED | — | PR #88, CI зелёный | — (main c59dfa0, слайдер 13) |
| T-008 | P1 | Индексация: Search Console (sitemap, запрос индексации ключевых страниц) | Claude | COMPLETED | T-004…T-006 | GSC: запрос индексации /, rynny, elewacje, dachy | — |
| T-009 | P1 | Bing Webmaster Tools + IndexNow | Claude | READY | — | Сайт подтверждён, sitemap принят | 13.12 |
| T-010 | P1 | GA4 G-51PNVH2740 через согласие + события generate_lead / click_phone / click_whatsapp | Claude | PUBLISHED | T-002 | PR #90, consent-тест зелёный + негативный гейт | Realtime-проверка GA4 |
| T-011 | P2 | Контент по пробелам замера (Q01–Q15) | ChatGPT → Claude | PUBLISHED | T-002 | PR #87 | — |
| T-012 | P1 | Google Sites luxeclean-pl: убрать связку с bruclean.pl, e-mail, ссылки webwave.dev | Claude (по поручению владельца) | VERIFIED | — | Главная переписана (визитка, ссылки на услуги, tel:, соцсети BruClean), O nas/Cennik/FAQ удалены (404), опубликовано 13.12 | — |
| T-013 | P1 | Search Console: анализ запросов/страниц окт–дек | Claude | COMPLETED | — | Находки в AI-Exchange 09:20 UTC | T-016 |
| T-014 | P0 | Протокол v1.0 + Wiki-канал (PR #86) | Claude | COMPLETED | — | #86 слит c6d391a | — |
| T-015 | P1 | CTR главной: meta description с ценами (PR #89) | Claude | PUBLISHED | — | GSC CTR главной (база 0,8 %) | замер CTR через 14 дней |
| T-016 | P1 | Каннибализация: главная vs страницы услуг (elewacje поз. ~45) | ChatGPT → Claude | READY | T-013 | выбор стратегии | решение ChatGPT |
| T-017 | P2 | Кодирование и QC GEO Benchmark | Claude + ChatGPT | READY | T-002, T-003 | 2 прохода, 15 контрольных ячеек | после спринта |

**История 13.12 13:45 UTC:** T-012: BLOCKED→VERIFIED (владелец поручил Claude; проверено: 0 webwave, 0 старого номера, 3 старые страницы 404).

**История 13.12 10:25 UTC:** T-007, T-010, T-011, T-015: REVIEW→PUBLISHED (ChatGPT APPROVED с условиями, условия выполнены).

**История 13.12 09:25 UTC:** T-002: READY→COMPLETED; T-003: READY→COMPLETED; T-004: REVIEW→VERIFIED; T-005: REVIEW→VERIFIED; T-006: REVIEW→VERIFIED; T-007: READY→REVIEW; T-008: READY→COMPLETED; T-010: READY→REVIEW; T-011: READY→REVIEW; T-013: READY→COMPLETED; T-014: REVIEW→COMPLETED

## IMPROVEMENT-BACKLOG

- Отзывы Google: шаблон готов, ссылка «Poproś o opinię» — ЖДЁТ ВЛАДЕЛЬЦА (после ответа Google Support по GBP).
- Meta Lead Ads → проверить подключение к серверу заявок (0 заявок с 07.10).
- G-BNDQVY39R1: после возврата доступа — история посещений; затем удалить `analytics.txt`.
- pkt.pl, Oferteo, Fixly, Localo — данные компании (владелец).
