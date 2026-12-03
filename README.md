# Lynx Craft marketing

Marketing workspace for [LynxCraft](https://lynx-craft.com/sl/) — powered by [boring-marketing-skills](https://github.com/boringmarketer/boring-marketing-skills) (MIT).

**Policy:** drafts only. Agents write files here; nothing publishes, sends, schedules, or spends without explicit human approval.

## Purpose

- Keep durable brand memory under `brand/`
- Hold the standing brief in `MARKETING.md`
- Run marketing skills locally against that memory
- Store campaign drafts under `campaigns/` when work starts (none yet)

## Install / refresh skills

```bash
npx skills add boringmarketer/boring-marketing-skills --all --copy
```

This repo was seeded with that command (`skills-lock.json` pins the skill sources). Skills land in `.agents/skills/` (and `.claude/skills/` for Claude-compatible agents).

## How to run

1. Open this repo in Cursor (or another skills-aware agent).
2. Start from **`/start-here`** or name a skill (`site-audit`, `first-screen-check`, `keyword-research`, …).
3. Read `MARKETING.md` + `brand/` before drafting.
4. Write deliverables as drafts under `campaigns/<name>/` — do not publish.

## Layout

| Path | Role |
|---|---|
| `MARKETING.md` | Standing brief (goals, offer, constraints) |
| `brand/` | Voice, positioning, audience, VOC, competitors, keywords, assets |
| `.agents/skills/` | Installed boring-marketing-skills pack |
| `skills-lock.json` | Lockfile for skill versions |
| `campaigns/` | Dated draft deliverables (created when campaigns start) |

## License

Skill pack content remains under MIT from boring-marketing-skills. LynxCraft brand materials in `brand/` and `MARKETING.md` are project-owned operating docs.
