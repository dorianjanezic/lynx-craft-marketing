# Tracking checklist — CompleteRegistration (draft)
**No ad account access assumed.** Verify in Meta Events Manager + app/backend with engineering.

## Observed today (marketing site)
| Item | Value / note |
|---|---|
| Meta Pixel | `1668338414281705` — `fbq('track','PageView')` after **marketing consent** |
| GTM | `GTM-5THH33NN` |
| Consent | Cookie bar gates marketing; ads measurement may be sparse until consent |
| App | `https://app.lynx-craft.com/` — registration/onboarding lives here; **CompleteRegistration fire point unknown from public HTML alone** |

## KPI definition — USER MUST CONFIRM
What is **complete registration**? Pick one and document:

| Option | Example trigger | Pros | Cons |
|---|---|---|---|
| A | Account created (email/phone submitted) | Volume for learning | Soft quality |
| B | Email/SMS verified | Higher quality | Fewer events |
| C | Onboarding finished (shell complete) | Intent | Definition drift |
| D | First parcel / project saved | Strongest intent | Slowest learning |

**Recommendation for Meta learning:** start with **B or C**, mirror via CAPI; do not optimize for PageView or “Začnite tukaj” click alone.

## Pixel / browser checklist
- [ ] Pixel fires PageView on `/sl/novogradnja/` when marketing consent = yes  
- [ ] `CompleteRegistration` standard event fires **once** on chosen trigger  
- [ ] Event parameters: `content_name=novogradnja`, currency if any value assigned (usually 0)  
- [ ] Deduplicate browser vs CAPI with `event_id`  
- [ ] Test with Meta Pixel Helper + Test Events (app domain + marketing domain)  
- [ ] Prefer Advanced Matching (hashed email/phone) when consented  

## CAPI checklist
- [ ] Server sends `CompleteRegistration` from app auth service  
- [ ] Pass `fbp` / `fbc` / `fbclid` when available  
- [ ] Same `event_id` as browser if dual-fire  
- [ ] EMQ monitored after go-live  

## Funnel QA
- [ ] UTMs land on LP and survive click to app (or first-party attribution cookie `lc_attr` if used)  
- [ ] Exclude converters from prospecting once custom audience builds  
- [ ] Consent mode: document expected loss rate for iOS / rejected marketing cookies  

## Campaign settings (when human launches)
- [ ] Optimization event = CompleteRegistration (not Landing Page Views)  
- [ ] Ads named by cell ID (`MA-H2-A-v1`)  
- [ ] Campaign created **PAUSED** first; Debugger proof; then enable  

## Out of scope for agents
- Inventing Pixel IDs, access tokens, or CAPI secrets  
- Creating live campaigns or spending
