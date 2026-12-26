<h1 align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/hero-mobile.svg">
    <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/hero.svg">
    <img src="assets/hero.svg" width="100%" alt="Searchwright. A Claude Code plugin that finds SEO issues and fixes them in code.">
  </picture>
</h1>

<p align="center">
  <a href="README.ru.md">Русский</a> ·
  <a href="#example">Example</a> ·
  <a href="#sample-report">Report</a> ·
  <a href="#results">Results</a> ·
  <a href="#request-an-audit"><b>Contact</b></a>
</p>

Searchwright checks up to **50,000 URLs** per crawl against Google and Yandex guidelines. Each finding includes the affected URLs and a snippet of the page code. Searchwright makes fixes on a separate branch.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/how-it-works.svg">
    <img src="assets/how-it-works.svg" width="100%" alt="Crawl the site, fix the code on a separate branch, then rerun the checks.">
  </picture>
</p>

<details>
<summary><b>What the audit covers</b></summary>

- **Indexing** — redirects, canonicals, robots.txt, sitemaps, hreflang and JavaScript rendering.
- **Pages** — duplicate content, internal links, Schema.org, product feeds and Core Web Vitals.
- **Search visibility** — queries and clicks from Search Console and Yandex Webmaster, local search and AI crawlers.

Reports are available in English and Russian as HTML, PDF, Excel or CSV. The core audit needs no API keys.

</details>

## Example

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/canonical-mobile.svg">
    <source media="(max-width: 600px)" srcset="assets/canonical-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/canonical.svg">
    <img src="assets/canonical.svg" width="100%" alt="Product /p/1042. The canonical URL changes from /p/1042-mint to /p/1042. All 18 pages pass the recheck.">
  </picture>
</p>

In this fictional store, **18 product pages** pointed search engines to URLs that redirected back to the original pages. Searchwright set each canonical to the product’s direct URL and verified all 18 fixes.

## Sample report

<p align="center">
  <a href="https://fahrad20.github.io/Searchwright/report/">
    <picture>
      <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="docs/film/still/report-mobile.webp">
      <source media="(max-width: 600px)" srcset="docs/film/report-mobile.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="docs/film/still/report.webp">
      <img src="docs/film/report.webp" width="100%" alt="Screen recording of the sample report. The first page shows a score of 75 out of 100 and the main problems. A click on a problem opens its URL, the evidence and the fix. The contents lead to the action plan.">
    </picture>
  </a>
</p>

This is the audit of the test site: **132 pages, 90 findings**. Each finding lists the affected URLs, the evidence and the fix. **[Open the full report](https://fahrad20.github.io/Searchwright/report/)** on a phone or a computer.

## Results

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/javascript-mobile.svg">
    <source media="(max-width: 600px)" srcset="assets/javascript-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/javascript.svg">
    <img src="assets/javascript.svg" width="100%" alt="Next.js site, 26–27 November 2026. On 484 of 500 pages, content and links only appeared after JavaScript ran.">
  </picture>
</p>

Searchwright rendered the pages in a browser and found **134 canonical loops**. A second crawl returned the same findings and score.

<details>
<summary>More results from live sites</summary>

- On the same 500 URLs, Searchwright and Screaming Frog 25.2.0 both found 87 pages with metadata after `</head>`, 150 long descriptions and 15 URLs with parameters.
- On a React site, Searchwright fixed both issues on a separate branch and verified the changes on a development server.

</details>

### Test site

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/benchmark-mobile.svg">
    <source media="(max-width: 600px)" srcset="assets/benchmark-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/benchmark.svg">
    <img src="assets/benchmark.svg" width="100%" alt="Test site. 120 of 120 planted bugs detected, zero false positives. 2.4 seconds from crawling 500 pages to generating the HTML report.">
  </picture>
</p>

The benchmark measured time from crawl to HTML report on an Apple M1 Pro on 26 December 2026, the median of five runs. The test site has deliberately planted bugs and 33 clean pages. It was built alongside the checks, so these numbers don’t compare Searchwright with other tools.

## Request an audit

Tell me what you need and I’ll send a quote for an audit, code fixes or monitoring. Agencies can get branded reports and teams can request private access.

<p align="center">
  <a href="https://t.me/fahrad_l">
    <picture>
      <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/still/cta-mobile.svg">
      <source media="(max-width: 600px)" srcset="assets/cta-mobile.svg">
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/cta.svg">
      <img src="assets/cta.svg" width="100%" alt="Send your site URL to @fahrad_l on Telegram.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://t.me/fahrad_l"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/btn-telegram.svg"><img src="assets/btn-telegram.svg" height="46" alt="Telegram @fahrad_l"></picture></a>
  <a href="mailto:levonyanfahrad@gmail.com?subject=Searchwright%20audit"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/btn-email.svg"><img src="assets/btn-email.svg" height="46" alt="Email · levonyanfahrad@gmail.com"></picture></a>
  <a href="https://www.linkedin.com/in/levonyanfahrad"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/btn-linkedin.svg"><img src="assets/btn-linkedin.svg" height="46" alt="LinkedIn · Fahrad Levonyan"></picture></a>
  <a href="../../issues/new?template=order.yml"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/btn-order.svg"><img src="assets/btn-order.svg" height="46" alt="Request an audit publicly on GitHub"></picture></a>
</p>

GitHub requests are public. For a private conversation, use Telegram or email.

[Closed source · Usage rights](LICENSE)
