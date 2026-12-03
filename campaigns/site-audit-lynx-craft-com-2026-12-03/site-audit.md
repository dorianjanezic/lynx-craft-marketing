## SITE AUDIT: lynx-craft.com (draft)
3 Dec 2026 · 80 HTML pages crawled (site has ~2,020 sitemap URLs) · goal: getting found for SI Prenova + Novogradnja

**Draft only — no publish, send, or spend.**

**Fix first:** structured data mixes UK and SI entity details on the Slovenian home. JSON-LD on https://lynx-craft.com/sl/ carries Organization/PostalAddress with street `71-75 Shelton Street` (London Covent Garden) alongside locality `Ljubljana`, and business name strings flip between `lynxcraft` and `lynxcraft d.o.o.`. For a SI-first lead push, Google and AI answers need one clear SI entity (Lynxcraft d.o.o., Šmartinska 130, Ljubljana) on SI templates, with the UK company on EN/UK pages. Fix: split Organization markup by market/locale; align name, legal entity, address, and sameAs. About half a day for a developer who owns the head templates.

**Then, in this order:**

1. **Internal links still point at `/sl/tehnologija/`, which redirects to `/sl/kako-deluje/`.** The crawl saw that old path linked from 17 pages. Every extra hop dilutes crawl budget and confuses “how it works” as a money-adjacent page. Fix: update nav, footer, and in-body links to the final URL. Under an hour.

2. **Several content/library URLs lack an `x-default` hreflang.** Examples: https://lynx-craft.com/sl/viri/ and article URLs under it. With SL + EN as primary and HR live, missing `x-default` makes language selection noisier across mirrors. Fix: emit a full hreflang set (including `x-default`, usually pointing at EN or the market chooser you intend) on every localized money and content template. Half a day.

3. **Slovenian and English homes look “thin” to an HTML crawler’s main-content extractor** (script counted ~69–81 words on `/sl/` and `/`), while `/sl/prenova/` (~765 words) and `/sl/novogradnja/` (~647) are fine. Homes are card/path shells with heavy language chrome; AI crawlers that read HTML-only see little durable text. Fix: add a short, crawlable intro paragraph under the H1 that states the offer, markets, and what Kopilot does — without relying on image text. A few hours of copy + template work.

4. **Duplicate library titles on secondary language shells.** “Biblioteka | LynxCraft” repeats on HR/PL/SR library hubs (and similar short titles elsewhere). Those shells are frozen for marketing push, but duplicates still waste index quality. Fix: unique titles per locale (`Knjižnica` / `Library` / …) or `noindex` the frozen shells until you invest in them. An hour.

5. **Money-page images often omit width/height** (e.g. `/sl/` 7 of 13; `/sl/kako-deluje/` 9 of 19), which can cause layout shift on phones. Fix: set intrinsic dimensions on hero and case images. A few hours.

6. **Most sample articles hide a visible publish/updated date** (7 of 9 in the sample), which weakens trust signals for the content library that should compound SEO. Fix: show a human-readable date on `/sl/viri/` articles. Template change, under a day including QA.

**Also worth doing:** collapse `http://www.lynx-craft.com/` (2 hops) to a single HTTPS hop; trim oversized titles and pad ultra-short ones on hubs; add visible authors where missing; treat orphan municipal pSEO URLs cautiously — this crawl hit the 80-page cap, so “orphan” is weak evidence until a deeper pass.

**Checked and fine:** HTTPS on money pages; robots.txt allows `/` and declares the sitemap; soft 404 behaves correctly; money pages `/sl/`, `/sl/prenova/`, `/sl/novogradnja/` return 200, self-canonical, not noindex; AI search/assistant crawler names were allowed at the edge in this machine’s stand-in checks; `llms.txt` is present; sitemap.xml returns ~2,020 URLs with lastmod.

**Sources and assumptions:**
- Crawl of 80 HTML URLs starting at https://lynx-craft.com/sl/ on 3 Dec 2026 (~67s, 259 requests), plus link-check budget (136 link targets not fully checked). Sitemap lists ~2,020 URLs — findings that depend on full coverage are approximate.
- Core Web Vitals not checked (Google keyless PageSpeed quota exhausted). Re-run with `PAGESPEED_API_KEY` before treating speed as a ranked fix.
- CDN/bot checks send crawler names from this machine, not vendor IP ranges; no blocks seen.
- Not checked: Search Console index coverage; JS-rendered-only widgets beyond HTML facts; paid landing variants.
