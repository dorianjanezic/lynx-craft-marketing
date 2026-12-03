# site-audit notes (working record)

Date: 2026-12-03  
Target: https://lynx-craft.com/sl/  
Mode: capped full crawl (`--max-pages 80`, `--psi-templates 3`)  
Output dir: `campaigns/site-audit-lynx-craft-com-2026-12-03/`

## Verified by hand

- robots.txt: `User-agent: * / Allow: /` + sitemap — confirmed.
- Money pages 200, canonical self, no noindex: `/sl/`, `/sl/prenova/`, `/sl/novogradnja/`.
- Soft 404 probe returned real 404.
- Edge check: OAI-SearchBot / ChatGPT-User / GPTBot etc. got 200 on homepage stand-in requests.
- `/sl/tehnologija/` →  redirect to `/sl/kako-deluje/` (finding `internal_links_to_redirects`).
- Homepage crawler `word_count` 69 vs `page_facts.py` visible words 232 — extractor differs; still little durable prose vs prenova/novogradnja. Ranked as item 3, not fix-first.
- JSON-LD on `/sl/`: Organization + PostalAddress with Shelton Street + Ljubljana locality mix — confirmed via first-screen `page_facts`.
- PSI: HTTP 429 keyless quota — CWV left in `not_checked`.

## Merged / de-prioritized

- `thin_content` key_pages mostly language homes + shells; SI prenova/novogradnja above threshold — did not put “thin money pages” as fix-first.
- `orphan_pages` on municipal clusters: weak under 80-page cap — called out as assumption only.
- Duplicate Biblioteka titles: secondary locales frozen in MARKETING.md — kept on list but lower.
- `heading_structure` / `url_hygiene`: info only.

## Raw findings counts

1 high (`thin_content`), 2 medium (`hreflang_issues`, `title_duplicate`), 9 low, 2 info.

## Forward to developer

1. Split SI vs UK Organization JSON-LD by locale.  
2. Replace `/sl/tehnologija/` links.  
3. Complete hreflang + `x-default` on localized templates.  
4. Add crawlable intro copy on `/sl/` (and EN home if desired).  
5. Image width/height on heroes.  
6. Re-run audit with `PAGESPEED_API_KEY`.
