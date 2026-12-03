# Ad sets / audiences — Novogradnja Meta regs (SI)
Draft only · **€0 spend** · Advantage+ audience doctrine (creative-as-targeting)

## Campaign shell (when approved)
- **Objective:** Conversions → **CompleteRegistration** (confirm event name in Events Manager)  
- **Structure (if daily ≤ ~€50):** 1 campaign · **1–2 ad sets** · 3–4 ads each (matrix round 1)  
- **Do not** split by city on a small budget

## Ad set 1 — Prospecting SI (primary)
| Setting | Draft value |
|---|---|
| Name | `NG-REG-PROS-SI-A1` |
| Geo | **Slovenia** only |
| Language | Slovenian (or delivery language SI) |
| Age | 28–55 (hypothesis — confirm with user; housing self-builders skew adult homeowners) |
| Gender | All |
| Advantage+ audience | **On** (default) |
| Detailed targeting | Optional *suggestions only* (system expands): Real estate investing, Home improvement, Architecture, Residential construction, Home financing — **do not** build 10 narrow stacks |
| Placements | Advantage+ placements |
| Optimization | CompleteRegistration |
| Attribution | 7-day click / 1-day view (confirm account default) |
| Exclusions | Existing registered users / customers (once custom audience exists); employees |

### Interest / behavior hypotheses (suggestions, not hard filters)
- Parcel / land purchase intent proxies: real estate, mortgages, home building content engagers  
- Lookalike **placeholders** (create only after ≥100–300 quality regs): LAL 1% SI of CompleteRegistration; LAL of high-value app users (parcel saved / feasibility started) — **IDs TBD**

## Ad set 2 — Retargeting SI (placeholder — round 2)
| Setting | Draft value |
|---|---|
| Name | `NG-REG-RTG-SI` |
| Geo | Slovenia |
| Audience | Site visitors `/sl/novogradnja/` 30d who did **not** CompleteRegistration; App open without reg (if available) |
| Creative | Offer-forward free registration (A5) + proof testimonial static |
| Budget share | Only after prospecting has volume; else skip |

## Lookalike placeholders (do not invent pixel data)
| Audience | Source | Status |
|---|---|---|
| LAL-CR-1 | CompleteRegistration 180d | **Pending** event definition + volume |
| LAL-FEAS | Users who started študija izvedljivosti | **Pending** app event |
| LAL-ENGAGED | Video 50% / LP view content | Optional mid-funnel |

## Special category note
Self-build / housing tooling may trigger Meta **Special Ad Category — Housing**. Flag for human confirmation before go-live; if required, targeting options narrow — plan assumes declaration if Meta classifies the ads as housing.
