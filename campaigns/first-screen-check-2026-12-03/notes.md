# first-screen-check notes

Date: 2026-12-03  
Pages: `/sl/`, `/sl/prenova/`, `/sl/novogradnja/`  
Method: `page_facts.py` phone UA + manual HTML price/CTA grep

## Verified

- Prenova H1 matches positioning angle.  
- €49 in JSON-LD Offer; visible “49 €” lower on page; not in hero band.  
- CTAs: app.lynx-craft.com / renovation.lynx-craft.com landing + login.  
- No tel: links; brand.yaml lists SI phone 031-832-029.  
- Awards images on home; no rating/stars strings in HTML facts.  
- Language switcher duplicated in opening words on home + novogradnja.

## Judgment calls

- Did not fail Prenova for missing phone — SaaS checkout path is primary.  
- Ranked missing €49 on first screen above home language-chrome clutter because Prenova is the 30-day lead wedge.  
- No ad-text promise supplied; used MARKETING.md angle as the “ad/search promise.”

## Not done

- Real device screenshot / Firecrawl phone capture.  
- Ads Transparency pull for Meta/Google ads (paid ceiling €0).
