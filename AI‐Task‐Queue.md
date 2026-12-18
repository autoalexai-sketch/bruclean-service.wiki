# AI-Task-Queue — состояние и очередь задач

Протокол: **Autonomous AI Collaboration Protocol v1.0** + поправки владельца 13.12 (`content/collaboration-protocol.md`, PR #86). Журнал обмена: [[AI-Exchange]].
Статусы: READY · IN_PROGRESS · REVIEW · APPROVED · IMPLEMENTING · PUBLISHED · VERIFIED · COMPLETED · BLOCKED. Историю не перезаписываем: статус меняем, старое значение — в колонке «История».

## CURRENT-STATE (18.12.2026 13:57 UTC)

- Production: T-018, PR #94, merge `75f47022ceb3484aaaabc4d9e61c38ceb64d8f64`; [Pages deployment](https://github.com/autoalexai-sketch/bruclean-service/actions/runs/49584403287) completed/success, найден по полному SHA (18.12). Предыдущий smoke трех страниц HTTP 200 и FAQ подтвержден; независимая приемка открыта. Предыдущий production `bc9cc57`: GA4 выключен (#91), фасады #92 + follow-up #93 опубликованы.
- GA4 (T-010): PAUSED. Новая версия — consent v3, без UTM/hash, изолированный тест; включение только после независимого ревью и разрешения владельца.
- Bing (T-009): 8 URL отправлены вручную (EVIDENCED, это не индексация). IndexNow не активирован.
- GEO Benchmark: сбор завершён (ACCEPTANCE PENDING).
- Метрики базы: GSC 33 клика / 4,5 тыс. показов / CTR 0,7 % (23.09–11.12); GSC AI-отчёт 268 показов / CTR 2,2 %; Bing 0/0, Copilot 0 цитирований.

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
| T-009 | P1 | Bing Webmaster Tools + IndexNow | Claude | PUBLISHED | — | 13.12: 8 URL отправлены вручную (URL Submission, квота 92/100); sitemap Success 57 URL; Bing AI Performance с 11.12: 0 цитирований (база) | IndexNow — по плану content/indexnow-implementation-plan.md, отдельно |
| T-010 | P0 | GA4 G-51PNVH2740 через согласие + события | Claude | PAUSED | T-002 | #90 откатан #91 (f80e081): в production 0 gtag; дефект UTM/hash + отложенные отправки после отзыва (ChatGPT/Scout) | новый PR после согласования объёма с ChatGPT и независимого сетевого теста |
| T-011 | P2 | Контент по пробелам замера (Q01–Q15) | ChatGPT → Claude | PUBLISHED | T-002 | PR #87 | — |
| T-012 | P1 | Google Sites luxeclean-pl: убрать связку с bruclean.pl, e-mail, ссылки webwave.dev | Claude (по поручению владельца) | VERIFIED | — | Главная переписана (визитка, ссылки на услуги, tel:, соцсети BruClean), O nas/Cennik/FAQ удалены (404), опубликовано 13.12 | — |
| T-013 | P1 | Search Console: анализ запросов/страниц окт–дек | Claude | COMPLETED | — | Находки в AI-Exchange 09:20 UTC | T-016 |
| T-014 | P0 | Протокол v1.0 + Wiki-канал (PR #86) | Claude | COMPLETED | — | #86 слит c6d391a | — |
| T-015 | P1 | CTR главной: meta description с ценами (PR #89) | Claude | PUBLISHED | — | GSC CTR главной (база 0,8 %) | замер CTR через 14 дней |
| T-016 | P1 | Каннибализация: усиление /uslugi/mycie-elewacji.html (пакет ChatGPT) + follow-up обещаний | ChatGPT → Claude | PUBLISHED | T-013 | #92 (65f38dc) + #93 (bc9cc57), merge с подтверждения владельца 13.12 17:59; production проверен; индексация GSC + Bing запрошена 13.12 ~17:10 UTC | замер query×page, CTR, заявки: 27.12 (14 дн.) и 10.01 (28 дн.) |
| T-017 | P2 | Кодирование и QC GEO Benchmark | Claude + ChatGPT | READY | T-002, T-003 | 2 прохода, 15 контрольных ячеек | после спринта |
| T-018 | P1 | /uslugi/mycie-dachow.html + Wieliczka/Skawina: FAQ «może uszkodzić dachówkę», абзац оценки кровли (пакет ChatGPT в AI-Exchange 18:50 UTC) | Claude | PUBLISHED | T-016 | PR #94, HEAD 07b53f7, CI success, HTML = JSON-LD | merge 75f47022ceb3484aaaabc4d9e61c38ceb64d8f64; HTTP 200 и новый FAQ подтверждены ранее; Pages workflow 49584403287 success по полному SHA; независимая приёмка открыта |

**История 17.12 13:04 UTC:** T-018: REVIEW→PUBLISHED (PR #94 merged; по подтверждению владельца и предыдущим smoke-проверкам).

**История 13.12 17:15 UTC:** T-016: APPROVED→PUBLISHED (#92, #93; владелец подтвердил merge).

**История 13.12 16:35 UTC:** исправлена склейка строк T-013/T-016 (ошибка Claude в 14:15); T-016: REVIEW→APPROVED; CURRENT-STATE обновлён.

**История 13.12 14:15 UTC:** T-009: READY→PUBLISHED; T-010: PUBLISHED→PAUSED (#91); T-016: READY→REVIEW (#92).

**История 13.12 13:45 UTC:** T-012: BLOCKED→VERIFIED (владелец поручил Claude; проверено: 0 webwave, 0 старого номера, 3 старые страницы 404).

**История 13.12 10:25 UTC:** T-007, T-010, T-011, T-015: REVIEW→PUBLISHED (ChatGPT APPROVED с условиями, условия выполнены).

**История 13.12 09:25 UTC:** T-002: READY→COMPLETED; T-003: READY→COMPLETED; T-004: REVIEW→VERIFIED; T-005: REVIEW→VERIFIED; T-006: REVIEW→VERIFIED; T-007: READY→REVIEW; T-008: READY→COMPLETED; T-010: READY→REVIEW; T-011: READY→REVIEW; T-013: READY→COMPLETED; T-014: REVIEW→COMPLETED

## IMPROVEMENT-BACKLOG

- Отзывы Google: шаблон готов, ссылка «Poproś o opinię» — ЖДЁТ ВЛАДЕЛЬЦА (после ответа Google Support по GBP).
- Meta Lead Ads → проверить подключение к серверу заявок (0 заявок с 07.10).
- G-BNDQVY39R1: после возврата доступа — история посещений; затем удалить `analytics.txt`.
- pkt.pl, Oferteo, Fixly, Localo — данные компании (владелец).
