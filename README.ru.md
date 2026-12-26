<h1 align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/hero-mobile.ru.svg">
    <source media="(max-width: 600px)" srcset="assets/hero-mobile.ru.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/hero.ru.svg">
    <img src="assets/hero.ru.svg" width="100%" alt="Searchwright. Плагин для Claude Code находит ошибки SEO и исправляет их в коде.">
  </picture>
</h1>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#пример">Пример</a> ·
  <a href="#пример-отчёта">Отчёт</a> ·
  <a href="#результаты">Замеры</a> ·
  <a href="#заказать-аудит"><b>Заказать</b></a>
</p>

Searchwright проверяет до **50 000 URL** за один обход по правилам Google и Яндекса. Для каждой ошибки показывает адреса страниц и фрагмент кода. Правки вносит в отдельной ветке.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/how-it-works.ru.svg">
    <img src="assets/how-it-works.ru.svg" width="100%" alt="Обход сайта, правки в отдельной ветке и повторная проверка.">
  </picture>
</p>

<details>
<summary><b>Что входит в аудит</b></summary>

- **Индексация** — редиректы, canonical, robots.txt, карты сайта, hreflang и страницы на JavaScript.
- **Страницы** — дубли текстов, внутренние ссылки, Schema.org, товарные фиды и Core Web Vitals.
- **Видимость в поиске** — запросы и клики из Search Console и Яндекс Вебмастера, локальный поиск и доступ ИИ-роботов.

Отчёты на русском и английском доступны в HTML, PDF, Excel и CSV. Для основного аудита ключи API не нужны.

</details>

## Пример

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/canonical-mobile.ru.svg">
    <source media="(max-width: 600px)" srcset="assets/canonical-mobile.ru.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/canonical.ru.svg">
    <img src="assets/canonical.ru.svg" width="100%" alt="Карточка /p/1042. Вместо /p/1042-mint в canonical указан прямой адрес /p/1042. Проверку прошли все 18 карточек.">
  </picture>
</p>

В вымышленном магазине на **18 карточках товаров** тег `canonical` указывал на другой адрес. Тот сразу перенаправлял поисковика назад. Searchwright указал прямой адрес каждой карточки и проверил все 18 правок.

## Пример отчёта

<p align="center">
  <a href="https://fahrad20.github.io/Searchwright/report/ru/">
    <picture>
      <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/film/still/report-mobile.ru.webp">
      <source media="(max-width: 600px)" srcset="docs/film/report-mobile.ru.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="docs/film/still/report.ru.webp">
      <img src="docs/film/report.ru.webp" width="100%" alt="Запись экрана: пример отчёта. На первом экране оценка 75 из 100 и главные проблемы. По щелчку на проблему открываются её адрес, доказательство и рекомендация. Из содержания можно перейти к плану действий.">
    </picture>
  </a>
</p>

Это аудит тестового сайта: **132 страницы, 90 находок**. У каждой указаны адреса, доказательство и рекомендация. **[Открыть полный отчёт](https://fahrad20.github.io/Searchwright/report/ru/)** можно с телефона и с компьютера.

## Результаты

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/javascript-mobile.ru.svg">
    <source media="(max-width: 600px)" srcset="assets/javascript-mobile.ru.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/javascript.ru.svg">
    <img src="assets/javascript.ru.svg" width="100%" alt="Сайт на Next.js, 26–27 ноября 2026 года. На 484 из 500 страниц контент и ссылки появились только после выполнения JavaScript.">
  </picture>
</p>

Searchwright отрисовал страницы в браузере и нашёл **134 петли** из-за `canonical` и редиректов. Повторный обход дал ту же оценку и тот же список ошибок.

<details>
<summary>Ещё два результата на реальных сайтах</summary>

- На тех же 500 адресах Searchwright и Screaming Frog 25.2.0 нашли 87 страниц с метаданными после `</head>`, 150 длинных описаний и 15 адресов с параметрами.
- На сайте с React Searchwright исправил обе найденные ошибки в отдельной ветке и подтвердил правки на сервере разработки.

</details>

### Тестовый сайт

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/benchmark-mobile.ru.svg">
    <source media="(max-width: 600px)" srcset="assets/benchmark-mobile.ru.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/benchmark.ru.svg">
    <img src="assets/benchmark.ru.svg" width="100%" alt="Тестовый сайт. Обнаружено 120 ошибок из 120, ложных срабатываний нет. От обхода 500 страниц до HTML-отчёта прошло 2,4 секунды.">
  </picture>
</p>

26 декабря 2026 года на Apple M1 Pro измерили время от начала обхода до готового HTML-отчёта, взята медиана пяти запусков. В тесте были страницы с заранее известными ошибками и 33 чистые страницы. Сайт сделан вместе с проверками, поэтому сравнивать по этим цифрам Searchwright с другими инструментами нельзя.

## Заказать аудит

Опиши задачу, и я оценю стоимость аудита, правок в коде или мониторинга. Для агентств есть отчёты под своим брендом, для команд — закрытый доступ.

<p align="center">
  <a href="https://t.me/fahrad_l">
    <picture>
      <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/cta-mobile.ru.svg">
      <source media="(max-width: 600px)" srcset="assets/cta-mobile.ru.svg">
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/cta.ru.svg">
      <img src="assets/cta.ru.svg" width="100%" alt="Пришли ссылку на сайт в Telegram, @fahrad_l.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://t.me/fahrad_l"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/btn-telegram.ru.svg"><img src="assets/btn-telegram.ru.svg" height="46" alt="Telegram @fahrad_l"></picture></a>
  <a href="mailto:levonyanfahrad@gmail.com?subject=Searchwright%3A%20%D0%B0%D1%83%D0%B4%D0%B8%D1%82"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/btn-email.ru.svg"><img src="assets/btn-email.ru.svg" height="46" alt="Почта · levonyanfahrad@gmail.com"></picture></a>
  <a href="https://www.linkedin.com/in/levonyanfahrad"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/btn-linkedin.ru.svg"><img src="assets/btn-linkedin.ru.svg" height="46" alt="LinkedIn · Fahrad Levonyan"></picture></a>
  <a href="../../issues/new?template=order.yml"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/btn-order.ru.svg"><img src="assets/btn-order.ru.svg" height="46" alt="Заказать аудит через публичную заявку на GitHub"></picture></a>
</p>

Заявки на GitHub видны всем. Адрес сайта можно прислать лично в Telegram или по почте.

[Исходный код закрыт · Условия использования](LICENSE)
