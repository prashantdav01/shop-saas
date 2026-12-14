# Shop SaaS

Multi-tenant inventory and billing for Indian electrical and electronics shops.

## Start here

| File | What it is | Edit? |
| --- | --- | --- |
| RULES.md | Project rules | Yes, then `pnpm rules:sync` |
| roles/claude.md | Claude Code's role | Yes, then `pnpm rules:sync` |
| CLAUDE.md | What Claude Code reads each session | No, generated |
| DECISIONS.md | Every decision, and rejected review findings | Yes, add a row |
| BACKLOG.md | Low-severity review findings | Yes |
| docs/AI_ROLES.md | Who does what | Yes |
| docs/DESIGN_REVIEW_PROTOCOL.md | Checklist for every screen | Yes |

Commands are listed in RULES.md under Commands.

## Run the whole app (production-like)

Needs Docker only:

```bash
pnpm stack:up
```

Then open http://localhost:8080. API health: http://localhost:8080/api/health. Stop with `pnpm stack:down`.
CI publishes the images on every merge to `main`: `ghcr.io/prashantdav01/shop-api` and `ghcr.io/prashantdav01/shop-web` (tags `main` and `sha-<commit>`).
