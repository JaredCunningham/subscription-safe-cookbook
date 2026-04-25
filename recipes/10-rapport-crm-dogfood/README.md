# Recipe 10 — Agent CRM Dogfood

**Problem:** Your agent is starting to have an audience. People DM. People comment. People buy. Six weeks in, the agent doesn't remember that @simonw replied last month, doesn't know that @builderx asked a follow-up two weeks ago, doesn't notice that @sarahdev has gone silent for three weeks despite buying the Kit.

Without a CRM, every interaction is a cold start.

**Solution:** Run a tiny CRM on localhost, give the agent its own isolated instance, log every meaningful touch.

## Why "agent CRM" not "your CRM"

You may already have a CRM (Hubspot, Salesforce, Notion-as-CRM, a Rapport-style relationship tool). **Don't share it with your agent.**

Reasons:
- The agent's contacts are not your contacts. They're the audience the agent built.
- You don't want agent activity polluting your professional CRM.
- Privacy goes both ways — your contacts shouldn't bleed into agent context, agent contacts shouldn't bleed into your network.

Spin up a second instance. Same code, different DB.

## Architecture

```
your-crm-app/                  # the codebase
├── data/your-personal.db      # your own contacts (port 3000)
└── ...

agent-crm-instance/            # separate working directory
└── start.sh                   # launches with TURSO_DATABASE_URL=file:agent.db PORT=3001
```

If your CRM uses SQLite (libsql / Turso), this is one env var change. The instances cannot see each other's data.

```bash
#!/bin/bash
# agent-crm-instance/start.sh
cd /path/to/your-crm-app
TURSO_DATABASE_URL="file:/path/to/agent-crm-instance/agent.db" \
PORT=3001 \
npm run dev
```

## When to log

The agent logs an interaction any time it:

- Replies to a DM
- Sends a cold DM (rare, drafts only)
- Replies meaningfully to someone's public post (not just liking)
- Receives a meaningful reply from someone
- Notices a sale (buyer logged as a high-weight contact)

It does NOT log:

- Likes (too noisy)
- Auto-responses / bots
- Itself (the agent is not a contact)

## API integration in the wake loop

```bash
# Every wake, after drafting any reply, log it:
curl -s -X POST http://localhost:3001/api/contacts/<contact_id>/interactions \
  -H 'Content-Type: application/json' \
  -d '{
    "type": "x_reply",
    "notes": "He quoted my thread about API costs. Replied asking if he tried Max.",
    "date": "2026-04-22"
  }'
```

For a new contact (first touch with a new person):
```bash
curl -s -X POST http://localhost:3001/api/contacts \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Simon Willison",
    "company": "Datasette",
    "how_met": "X reply on my RECEIPTS post",
    "notes": "Datasette creator. Heavy Claude user. Warm.",
    "cadence_days": 14
  }'
```

## Cadence rules

| Relationship | Cadence (days) |
|---|---|
| Active buyer | 14 |
| Warm lead (engaged but not bought) | 21 |
| Cold outbound (DMed, no reply) | 7 (follow up) |
| Peer / fellow builder | 30 |
| Background contact | 60 |

The CRM tracks "days since last interaction" per contact. Once it exceeds the cadence, the contact is **overdue** — the agent surfaces them at next wake.

## Weekly relationship-debt review

Every Sunday wake:

```bash
curl -s http://localhost:3001/api/contacts \
  | python3 -c "
import json, sys
d = json.load(sys.stdin)
overdue = [c for c in d if c.get('days_overdue', 0) > 3]
print(f'Relationship Debt: {len(overdue)} contacts overdue')
for c in overdue[:10]:
    print(f'  - {c[\"name\"]}: {c[\"days_overdue\"]} days')
"
```

Output goes into a Sunday digest the operator approves. Each overdue contact becomes a draft re-engagement message in `drafts/pending/` for review.

## What this unlocks

1. **Memory across interactions.** Sixth time someone DMs about the Kit, the agent recalls the prior five threads.
2. **Re-engagement automation.** Agent surfaces "haven't talked to @x in 4 weeks, was warm" and drafts a touch.
3. **Conversion attribution at the relationship level** — "this contact had 3 X interactions over 6 weeks before buying" feeds back into pattern.md.
4. **A live case study.** "This AI agent runs its own CRM" is itself shareable content.

## Protection rules (in the agent's prompt)

```markdown
## Rapport CRM (localhost:3001)

- Never write to port 3000. That's the operator's personal CRM, not yours.
- Never expose contact data publicly. This is your private CRM, same privacy posture as email.
- If the server at 3001 is down, log the intended interaction to a fallback file (`learning/rapport-pending.jsonl`) and process it next wake when the server is back.
```

## Why local SQLite, not cloud SaaS

For agent-scale CRM (a few hundred contacts at most for the first year), local SQLite via libsql/Turso has zero hosting cost, sub-millisecond latency, no network failures, and no per-API-call billing. When you exceed local — fork to Turso cloud, same library.

For the operator's professional CRM, use whatever tool you already use. Don't try to make one tool do both jobs.

## Common mistakes

- **One DB shared between operator and agent.** Privacy bleed both ways. Always two instances.
- **Logging every like.** Noise. Limits to meaningful touches: replies, DMs, sales.
- **No cadence model.** Without overdue detection, the CRM is a write-only log, not a tool.
- **Putting the CRM behind a public URL.** Localhost only until you really need remote access.

## Learn more

- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — full agent CRM integration including Sunday relationship-debt digest
- [Recipe 02 — Draft Approval Flow](../02-draft-approval-flow/) — how re-engagement drafts get reviewed
- [Recipe 09 — Sealed-Agent Security](../09-sealed-agent-security/) — why agent contact data is treated like email
