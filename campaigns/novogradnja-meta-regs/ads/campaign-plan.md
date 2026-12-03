# Campaign plan — novogradnja-meta-regs
Draft · **€0 spend / do not launch**

## Structure
- **1** Meta Conversions campaign (SI)  
- **1** prospecting ad set (Advantage+ audience, geo SI)  
- **4** static ads (MA-H1-A … MA-H4-A) in round 1  
- Video MA-H2-B / MA-H3-B only after assets exist  
- Retargeting ad set = round 2 placeholder

## Budget recommendation (CEILING SUGGESTION — PENDING USER APPROVAL)
| Item | Suggestion | Status |
|---|---|---|
| Active spend now | **€0** | Mandatory |
| Learning ceiling | **€30–40 / day** (~€900–1 200 / month) | **Pending approval — not authorized** |
| Rationale | Under ~€50/day: one campaign that can learn CompleteRegistration; avoid city splits | paid-ads doctrine |
| Kill rule | Per cell: ~**2× target CPA** spend + ≥3 days before kill; target CPA **TBD** by user | |

Do **not** create campaigns in Ads Manager until: budget approved, CompleteRegistration fires correctly, creatives delivered.

## Audience
See `ad-sets.md` — broad SI + creative-as-targeting; interest suggestions only.

## What round 1 answers
Which hook (direct / question / proof / contrarian) drives the cheapest **complete registrations**, not landing clicks.

## UTM (once)
`utm_source=meta&utm_medium=paid&utm_campaign=novogradnja-meta-regs&utm_content={cell_id}-v1`

## Launch checklist (human)
1. Confirm CompleteRegistration definition + Pixel/CAPI  
2. Approve budget ceiling > 0  
3. Produce static assets from creative briefs  
4. Confirm Special Ad Category if required  
5. Create campaign **PAUSED**, verify Events Debugger, then human enables spend  
6. Never let agents spend
