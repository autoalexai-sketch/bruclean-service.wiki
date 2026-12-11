# Discovery and Indexability

**4E.1 — COMPLETED.** Проверены техническая индексируемость канонических URL, favicon, sitemap и политика краулеров. Исторический снимок 4E.1 содержит исходное состояние до оптимизации. [Аудит](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/stage-4e-discovery-audit.md) · [Инвентарь](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/indexability-inventory.json) · [Политика краулеров](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/ai-crawler-policy-review.md)

**4E.2 — COMPLETED.** Релиз нормализовал 529 ссылок на алиасы и добавил корневой favicon ICO. По итогам приёмки все 57 канонических страниц прошли HTTPS и проверку self-canonical. Наборы URL в sitemap и llms.txt совпали. IndexNow не активирован. [PR #69](https://github.com/autoalexai-sketch/bruclean-service/pull/69) · [Отчёт релиза](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/stage-4e2-discovery-report.md) · [Приёмка](https://github.com/autoalexai-sketch/bruclean-service/issues/68)

Индексирование конкретным поисковиком и присутствие в AI-ответах проверяются отдельными методами. [GEO Benchmark](GEO-Benchmark)

**Контрольная проверка GSC 11.12.2026.** Отчёт «Индексирование страниц» (данные на 07.12.2026): 37 проиндексировано, 13 не проиндексировано. Причины: 9 — «просканирована, но пока не проиндексирована», 2 — переадресация, 2 — вариант с canonical. Проверка URL в реальном времени, 11.12: все 8 страниц, отправленных на индексацию, есть в индексе Google — realizacje, dla-biznesu, wspólnoty, zarządcy, obiekty komercyjne, lokalizacja nieszczelności, naprawa i uszczelnianie dachów, naprawa elewacji. В индексе также mycie-elewacji и mycie-dachow. Повторные запросы индексации не отправлялись. Следующие проверки — 15.12, 22.12, 08.01.

**Bing Webmaster Tools, 11.12.2026.** Сайт был виден только под старым входом. По согласию владельца импортирован из GSC в BWT под аккаунтом kontakt@brucleanservice.pl: доступ только на чтение, роль Administrator. Sitemap в этом аккаунте пока не добавлен. Отчёты BWT обрабатываются до 48 часов. Проверка URL в Bing, 21 ключевая страница:

| Статус в Bing | Страницы |
| --- | --- |
| ✅ В индексе (12) | главная, o-firmie, mycie-elewacji, mycie-dachow, mycie-kostki-brukowej, prace-wysokosciowe, czyszczenie-rynien, montaz-plotkow-sniegowych, czyszczenie-przemyslowe, malowanie-impregnacja, sprzatanie-pomieszczen, mycie-okien |
| ⚠️ Найдена, но не просканирована (6) | odsniezanie-dachow (с 20.11), realizacje, dla-biznesu, lokalizacja-nieszczelnosci-dachow, naprawa-uszczelnianie-dachow, naprawa-elewacji (с 08.12) |
| ❌ Bing не знает (3) | dla-biznesu/wspolnoty-mieszkaniowe, zarzadcy-nieruchomosci, obiekty-komercyjne-i-przemyslowe |

Вывод: 9 из 21 ключевой страницы в Bing не показываются. Это почти все страницы Stage 3 и страница о снеге с крыш. ChatGPT Search и Copilot опираются на индекс Bing, поэтому это частично объясняет пропуски в ответах ИИ на зимние запросы и на запросы для B2B (гипотеза). **Выполнено 11.12.2026 в 10:51 по согласию владельца.** Sitemap в BWT уже был: импортирован вместе с сайтом, просканирован 11.12, статус Success, найдено 57 URL. Повторно не отправлялся. Через URL Submission отправлены 9 непроиндексированных страниц, дневная квота 100, осталось 91. В истории BWT видна отправка 6 URL 08.12.2026. Из них lokalizacja-nieszczelnosci и dla-biznesu за 3 дня так и не просканированы. IndexNow не активирован. Повторная проверка — 15.12.
