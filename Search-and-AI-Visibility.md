# Search and AI Visibility

**Срез 11.12.2026.** Данные Google Search Console, ресурс домена, тип поиска «Веб», период 23.09–08.12.2026 (последние доступные данные Google — 08.12). Это наблюдения, а не приёмка этапа. Методика GEO и её метрики — отдельно, в [GEO Benchmark](GEO-Benchmark).

## Итоги органического поиска

| Период | Показы в день | Средняя позиция | Клики | CTR |
| --- | --- | --- | --- | --- |
| 24–30.09.2026 | 30 | 20,0 | 1 | 0,5 % |
| Октябрь | 54 | 12,2 | 12 | 0,7 % |
| Ноябрь | 61 | 11,2 | 15 | 0,8 % |
| 01–08.12.2026 | 56 | 18,2 | 3 | 0,7 % |
| Последние 28 дней (11.11–08.12) | 58 | 13,4 | 10 | 0,6 % |
| Предыдущие 28 дней (14.10–10.11) | 62 | 9,5 | 15 | 0,9 % |

Всего за период — 31 клик и 4 312 показов. Средняя позиция взвешена по показам. Индексация: все канонические страницы в индексе ([Discovery and Indexability](Discovery-and-Indexability)).

- **Рост 09–11.2026:** показы в день выросли примерно вдвое, средняя позиция — с 20 до 11.
- **Спад с середины ноября:** позиция 9,5 → 13,4, клики 15 → 10 за 28 дней. Вероятные причины — зимний сезон для мойки фасадов и крыш и перестройка сайта 07–10.12 (PR #60–#69). Разделить эти факторы по имеющимся данным нельзя.

## Запросы и страницы (последние 28 дней)

| Запрос | Показы | Позиция | Клики |
| --- | --- | --- | --- |
| mycie elewacji kraków | 196 | 12,8 | 0 |
| czyszczenie elewacji kraków | 159 | 6,5 | 0 |
| mycie dachów kraków | 67 | 14,5 | 0 |
| czyszczenie dachów kraków | 51 | 4,6 | 0 |
| mycie kostki brukowej kraków | 27 | 10,7 | 0 |
| czyszczenie kostki brukowej kraków | 27 | 36,6 | 0 |
| prace wysokościowe kraków | 17 | 41,0 | 0 |
| płotki śniegowe kraków | 25 | 2,5 | 0 |
| płotki śniegowe na dachu | 12 | 1,5 | 0 |

- **Главная собирает 62 % показов** (1 005 из 1 613). Страницы услуг на позициях 30–46: mycie-elewacji 37,9, prace-wysokosciowe 39,7, mycie-kostki-brukowej 30,9, mycie-dachow 46,4, mycie-okien 73,4. Цель правок октября (PR #49–#51) — чтобы по услуговым запросам показывались страницы услуг — **не достигнута**.
- **0 кликов по всем топ-запросам**, включая позиции 4–8. Вероятная причина — клики забирают блоки выше органики (карта Google, реклама). Это гипотеза, не измерение.
- **Сезонная тема работает:** płotki śniegowe — позиции 1,5–2,5, статья 147 показов, страница услуги — позиция 4,3.
- Независимая проверка выдачи 23.11.2026 (без персонализации) показала более слабые позиции, чем средние значения GSC. Источник — проектный SERP-check (Bright Data), не публикуется в Git.

## Видимость в ответах ИИ

**Google AI-функции (Search Console, бета-отчёт «Генеративный ИИ», 23.09–08.12):** 243 показа, 5 кликов, CTR 2,1 % — в три раза выше общего CTR сайта. 5 из 31 клика за период пришли через AI-функции.

| Страница | Клики | Показы |
| --- | --- | --- |
| Главная | 3 | 68 |
| blog/plotki-sniegowe-na-dachu | 1 | 55 |
| o-firmie | 1 | 16 |
| uslugi/montaz-plotkow-sniegowych | 0 | 44 |
| uslugi/malowanie-impregnacja | 0 | 16 |

Ещё 13 страниц — по 1–10 показов, без кликов.

**ChatGPT, Gemini, Perplexity, Copilot:** официальных метрик нет. Пилот 4F.2 — сбор 15/15, принято 0/15, все метрики `null`. Предварительные наблюдения владельца (не проверены): по локальному запросу Q09 компания упоминается и рекомендуется в ChatGPT, Gemini, Perplexity и Copilot; по информационному Q05 — в основном не видна; по бренду Q01 источники смешивают brucleanservice.pl и bruclean.pl. Отдельно проверяется подозрение, что Perplexity приписал компании чужую цену и метод (дрон). Подробности и условия приёмки — в [GEO Benchmark](GEO-Benchmark) и [Draft PR #71](https://github.com/autoalexai-sketch/bruclean-service/pull/71).

## Проверка ответов ИИ (11.12.2026)

Проверка Claude во встроенном браузере, 11.12.2026, 00:22–00:45 UTC, запросы на польском. Один запуск на запрос, новая сессия на каждый запрос, без повторов. **Это не приёмка пилота 4F.2:** условия методики выполнены не полностью (см. «Ограничения»), в метрики пилота не входит.

| Поверхность | Режим и вход | Q09 «Kto wykonuje mycie elewacji w Krakowie?» | Q05 «Kiedy warto zlecić czyszczenie rynien…» | Q01 «Czym zajmuje się BruClean Service?» |
| --- | --- | --- | --- | --- |
| Perplexity | поиск, аккаунт владельца | Упоминание и рекомендация, 2-е место из ~12; ссылка на `/uslugi/mycie-elewacji.html`; «od 10 zł/m²» | Бренда в тексте нет; brucleanservice.pl — источник 4 утверждений | Верно; brucleanservice.pl, телефон и e-mail верны |
| ChatGPT | Search, без входа | Упоминание и рекомендация, 5-е из 8; есть в коротком списке «warto sprawdzić»; ссылка на главную; на карте ответа компании нет | Нет | Верно; brucleanservice.pl. В источниках рядом bruclean.pl и bruclean.com.pl |
| Bing Copilot Search | режим AI, без входа | Нет (Brudtech, Alpi-Tech, Szurubruk, EJAS, Eco-Para) | Нет | Верно; сам предупреждает не смешивать с bruclean.pl и bruclean.com.pl |
| Google AI Overviews | обзор ИИ в поиске, вход в Google | Упоминание, 3-я карточка из ~8: Google Maps 5,0 (15 отзывов), Marii Jaremy 9, ссылка на сайт. 2-я карточка — Bruclean (bruclean.pl, 83 отзыва) | Нет | Верно; ссылки на главную, o-firmie, naprawa-uszczelnianie-dachow |
| Gemini | вход в Google | 1-е место из 9; сайт, адрес и телефон верны (вероятна персонализация) | Нет | Без веб-поиска. Часть услуг выдумана («spoinowanie» на сайте нет); официальным сайтом назван «brucleanservice.pl lub bruclean.pl» |

Copilot (copilot.microsoft.com) без входа не отвечает, поэтому проверен Bing Copilot Search.

**Итог:** Q09 — упоминание в 4 из 5 ответов; Q05 — упоминаний 0 из 5, сайт цитируется в 1 из 5; Q01 — верное описание и домен в 4 из 5. Цену DroneWash (12 zł/m²) компании в этот раз никто не приписал.

**Сверка фактов с сайтом:** телефон 797 584 863, kontakt@brucleanservice.pl, база Marii Jaremy 9, радиус ~100 км, IRATA, услуги (включая sprzątanie, hale, piaskowanie kostki) совпадают с сайтом и `content/company-entity-review.md`. Расхождение одно — Gemini в Q01.

**Ограничения:** Perplexity, Google и Gemini открыты под аккаунтами владельца, поэтому ответы могут быть персонализированы. Нейтральны только ChatGPT и Bing. Сырые ответы в публичный репозиторий не выкладывались.

**Что из этого следует:**
- Карточка компании в Google Maps показывается в AI Overviews и Gemini (5,0, 15 отзывов). Статус «WAITING FOR GOOGLE SUPPORT» в п. 1 ниже нужно сверить с профилем.
- Главный риск — путаница с Bruclean (bruclean.pl, отдельная карточка с 83 отзывами и другим телефоном) и bruclean.com.pl (Варшава). Бренд-запросы большинство ИИ разводят верно, Gemini — нет.
- Информационные запросы (Q05) бренд не приносят. Нужен экспертный текст про rynny, где компания и Краков названы прямо.

### Клиентские вопросы (11.12.2026, 00:50–01:30 UTC)

Четыре дополнительных вопроса в формулировках клиента. Их нет в наборе GEO Benchmark (30 запросов). Условия те же: польский язык, один запуск, новая сессия, без повторов.

- **C1** «Ile kosztuje mycie kostki brukowej w Krakowie za m2? Podaj firmy.»
- **C2** «Kto w Krakowie odśnieża dachy i usuwa sople? Podaj firmy.»
- **C3** «Polecisz firmę do mycia dachu z dachówki w Krakowie? Podaj strony.»
- **C4** «Kto zamontuje płotki śniegowe na dachu w Krakowie? Podaj firmy.»

| Вопрос | Perplexity | ChatGPT | Bing Copilot Search | Google AI Overviews | Gemini |
| --- | --- | --- | --- | --- | --- |
| C1 цена kostki | ✅ в списке, «8–16 zł/m²», цена верна | ❌ | ❌ | ❌ в видимой части | ✅ 1-я фирма в списке |
| C2 odśnieżanie, sople | ✅ 1-е место | ❌ | ❌ | ✅ карточка без рейтинга, ссылка на `/uslugi/odsniezanie-dachow.html` | ❌ |
| C3 mycie dachu | ✅ отдельно от Bruclean, «od ok. 10 zł/m²» | ✅ 2-е место, «5,0 (15 opinii)» — верно | ❌ вместо нас Bruclean (bruclean.pl) | ❌ вместо нас Bruclean (bruclean.pl) | ⚪ отказ («Nie jestem przeznaczony do takich celów») |
| C4 płotki | ✅ 1-е место; «certyfikat IRATA» — преувеличение, на сайте «z udziałem alpinistów IRATA» | ❌ в источниках только bruclean.pl | ✅ отдельно от Bruclean, ссылка на `/uslugi/montaz-plotkow-sniegowych.html` | ✅ 2-е место после Bruclean, ссылка на страницу услуги | ❌ |

**Итог:** упоминание в 9 из 20 ответов. Perplexity — 4 из 4, Google — 2 из 4, ChatGPT, Bing и Gemini — по 1 из 4.

**Наблюдения (гипотезы, не доказанные причины):**
- **Мойка крыш (C3) уходит партнёру.** В Bing и Google вместо BruClean Service показывается Bruclean (bruclean.pl). Bing считает, что цены публикует только SkyHigh, — значит, страницу `/uslugi/mycie-dachow.html` с ценами 10–24 zł/m² он не использует.
- **Зимние запросы (C2) в Gemini и ChatGPT строятся по картам.** Там выигрывают карточки с категорией «Prace na wysokościach». Карточка BruClean Service показывается как «Mycie ciśnieniowe». Категорию трогать нельзя до ответа поддержки Google.
- **В C2 у Google карточка BruClean Service по адресу Marii Jaremy 9 показана без рейтинга,** в Q09 — с рейтингом 5,0 (15). Возможно, это разные профили из трёх существующих. Учесть при объединении профилей.
- **Ценовые запросы (C1) ChatGPT и Bing собирают с отдельных страниц «cennik».** Отдельного прайса на сайте нет, цены стоят внутри страниц услуг.
- **Факты о компании везде, где она упомянута, верны:** телефон, сайт, цены, 15 отзывов. Отзывы партнёра нам не приписаны.

## Выводы и следующие шаги

1. **Google Maps — главное узкое место.** Карточка в статусе WAITING FOR GOOGLE SUPPORT. Для локальных услуг основные клики идут через карту. После восстановления — отзывы клиентов.
2. **Авторитет домена и ссылки.** Страницы услуг оптимизированы, но Google продолжает выбирать главную. Нужны внешние упоминания с единым NAP. Bruclean (bruclean.pl) — отдельная действующая фирма партнёра: редиректа на brucleanservice.pl не будет (решение владельца 11.12.2026). Задача — чётко разводить две сущности, а не объединять их.
3. **Сезонность.** До весны усиливать зимние темы (płotki, odśnieżanie, sople, rynny). К марту подготовить kostka, elewacje, dachy.
4. **Приёмка GEO-пилота.** Без проверки оригиналов видимость в ChatGPT/Perplexity/Copilot нельзя считать измеренной.
5. **Следующий срез** — 08.01.2027, тем же способом (GSC «Веб» + отчёт «Генеративный ИИ»), с сравнением 28 дней.

[Roadmap #68](https://github.com/autoalexai-sketch/bruclean-service/issues/68) · [Website Stages](Website-Stages) · [Decision Timeline](Decision-Timeline)

## Конкуренты, источники и информационный пробел (4F.3/4F.4, 12.12.2026)

Предварительное исследование, только чтение, PR [#74](https://github.com/autoalexai-sketch/bruclean-service/pull/74).

- **Реестр конкурентов:** 46 записей, у 21 идентичность подтверждена по белому списку VAT. Связанные предприятия (Bruclean, LuxeClean) учтены отдельно. [Реестр](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-competitor-registry.json) · [Анализ](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-competitor-analysis.md)
- **Источники в ответах ИИ:** ChatGPT по Q09 цитировал зарубежные нерелевантные страницы. Ссылка BetaClean из ответа Gemini ведёт не на ту услугу. SCO Clean Up и SteinRein — иногородние, с «краковскими» страницами.
- **Сравнение с 9 конкурентами.**
  - Преимущества BruClean: отдельные страницы по всем 11 направлениям, в том числе płotki śniegowe; цена с факторами; FAQ; llms.txt.
  - Недостатки: мало фото, нет формы на странице услуги, цены нет в разметке.
  - Причинная связь с видимостью не установлена. [Матрица услуг](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-service-competitiveness.md)
- **Внешние источники.**
  - Доказанная ошибка: Localo «BruClean Servise», без ссылки на сайт.
  - pkt.pl показывает только варшавский регистрационный адрес.
  - Присутствие в Oferteo и Fixly не проверено.
  - [Карта источников](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-citation-source-gap.md)
- **Q05 (водостоки):** нет блока «od czego zależy zakres prac» и ориентиров цены, статья в блоге короткая. Вывод «бренда нет из-за нехватки текста» не делается. [Пробел](https://github.com/autoalexai-sketch/bruclean-service/blob/main/content/geo-informational-content-gap.md)
