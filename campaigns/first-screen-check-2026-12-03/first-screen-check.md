## FIRST SCREEN CHECK: LynxCraft SI money pages (draft)
3 Dec 2026 · phone UA HTML facts (no live screenshot lab) · drafts only

Pages checked:

1. https://lynx-craft.com/sl/ — primary path chooser  
2. https://lynx-craft.com/sl/prenova/ — primary offer (€49 Prenova)  
3. https://lynx-craft.com/sl/novogradnja/ — secondary offer (self-build copilot)

Promise assumed (from MARKETING.md / on-site): *know the real renovation cost before the first wall comes down*; tool proposes, professionals sign; SI price €49 one-time (VAT in), money-back if Lynx cannot produce an estimate.

**Fix first (Prenova page):** the €49 price is not on the first screen. H1 and early copy sell “cost before you tear down a wall” and “early access,” and the money-back line appears early, but the visible **49 €** / “Ena cena, brez naročnine” block sits further down (FAQ/pricing band). JSON-LD already has `Offer` `price: 49.00` `EUR`. For a paid module, the first screen should show the one-time price next to the primary CTA (“Zagotovite si zgodnji dostop”). Fix: move **49 €, enkratno, z DDV** into the hero band under the H1. Small copy/layout change.

**Then, in this order:**

1. **SL home first screen is crowded with language switcher chrome before the offer.** Opening reading order repeats the full language list twice before “Kopilot za novogradnjo / prenovo.” The H1 (*Vaš kopilot za gradnjo, prenovo ali prizidek hiše*) is good, and both paths are named, but phone visitors pay for a multi-market chrome tax. Fix: keep one compact language control; lead with the two path cards and a single primary CTA. Half a day of front-end + UX.

2. **Proof (stars / named review count) is missing from the first screen on all three pages.** Brand memory has strong named testimonials (Rok Snoj, Marjan Hribar, …) and awards; awards imagery appears, but no star rating + count near the CTA. Fix: add one true proof line on Prenova and Novogradnja heroes (testimonial snippet or rating only if the live profile number is accurate). A few hours.

3. **No `tel:` CTA on these pages.** For this product the primary action is app / renovation login (`https://app.lynx-craft.com/`, `https://renovation.lynx-craft.com/...`), not a call — that is acceptable for SaaS. Optional: put the SI number `031-832-029` as a secondary contact on Prenova for high-intent owners who won’t self-serve. Only if support can answer.

4. **Novogradnja hero leads with the product category, not the buyer’s fear.** H1 “Kopilot za gradnjo hiše” is clear; supporting line about dream home is softer than VOC (“bal sem se…”, budget overruns). Fix: elevate one concrete control/cost line above the fold (without inventing stats beyond what the page already states). Copy pass, under a day.

5. **Entity trust in the footer/JSON-LD still shows London Shelton Street alongside Ljubljana** on SI pages — same issue as the site audit. Customers who scroll or who see rich results may mistrust SI positioning. Fix with the structured-data split above.

**What already works**

- Viewport meta present; pages respond 200 on phone UA.  
- Prenova H1 matches the offer angle almost word-for-word.  
- Money-back (“100-odstotna garancija vračila denarja”) appears early on Prenova.  
- Clear primary CTAs: Začnite tukaj / Zagotovite si zgodnji dostop / Prijava.  
- No cookie/chat widgets detected covering the first screen in HTML.

**Sources and assumptions**

- HTML facts via phone user-agent fetch (`page_facts.py`); no Firecrawl screenshot pass in this run — treat layout-above-the-fold judgments as HTML-order estimates.  
- Price “49 €” confirmed in visible Prenova body and FAQ; not in the earliest hero words.  
- Classic local “tap-to-call” rubric adapted for SaaS: CTA-to-product outweighs phone.

**Files:** facts in this folder (`facts-sl-home.txt`, `facts-sl-prenova.txt`, `facts-sl-novogradnja.txt`).
