# Affiliate program skills

Two free skills for AI agents that work for the owner of a product: one sets up an affiliate program on real figures, one finds the first people to promote it. They follow the open [Agent Skills](https://agentskills.io) format, so they work in Claude Code, Codex, Cursor, Gemini CLI and other agents that read `SKILL.md` files.

No account and no key. The figures come from the terms that about 4,400 affiliate programs publish, read live from [BestAffiliatePrograms.cc](https://bestaffiliateprograms.cc).

## Install

```bash
npx skills add founden-bot/affiliate-program-skills
```

Only one of them:

```bash
npx skills add founden-bot/affiliate-program-skills --skill find-affiliates
```

Or copy a folder from `skills/` into your agent's skills folder.

## The skills

| Skill | Ask your agent | What you get |
|---|---|---|
| [affiliate-program-launch](skills/affiliate-program-launch/SKILL.md) | "What should we pay affiliates?" | Commission, renewals, cookie window and payout rules next to what similar programs publish, the cost per customer in money, and a draft terms page |
| [find-affiliates](skills/find-affiliates/SKILL.md) | "Who could promote our product?" | Pages that compare your competitors and leave you out, each one opened and checked, a way to reach the writer, and a message to send |

## An example

> We sell scheduling software for $29 a month. About $24 of it is left after costs, and customers stay around 18 months. What should we pay people who promote it?

Figures as read on 26 December 2026:

| Term | Programs like it | Recommended |
|---|---|---|
| Commission | 25%, middle half 20% to 30% | 30% for the first 12 months: at most $104 of the $432 a customer leaves |
| Paid on renewals | 79% do | Yes, for 12 months |
| Cookie window | 60 days | 60 days |

## What they will not do

- Send a message to anyone. You get drafts, and you send them.
- Buy anything, publish a page or sign an agreement.
- Send a listing request before you have seen it and said yes.
- Promise replies or sales. Published terms say nothing about what affiliates earn.

## Who makes this

BestAffiliatePrograms.cc, a directory of affiliate programs. The first three publishers for a product are free and more cost money, which you would buy yourself on the site. Some of the links on the site are from its partners, and it might earn a commission if you click one.

Found a mistake? Open an issue.

## License

MIT


## Browser Tool & Q1 2027 Self-Serve Options
- **Competitor-Mention & Publisher Finder (first 3 free, no account):** https://bestaffiliateprograms.cc/tools/competitor-mentions ($2/publisher one-time via Stripe for extra verified publishers)
- **Q1 2027 SaaS Publisher Audit (476 publishers counted):** https://bestaffiliateprograms.cc/blog/how-to-find-affiliates-for-saas
- **Sponsored Program Cards (10 free Join clicks, then $1/Join click):** https://bestaffiliateprograms.cc/advertise
