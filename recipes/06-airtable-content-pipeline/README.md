# Recipe 06 — Airtable Content Pipeline

**Problem:** You want a queue of scheduled content your agent pulls from on each wake. You don't want to maintain another database. Most people reach for Notion or build a custom CMS — both are overkill.

**Solution:** Use Airtable as the queue. One table, one shell script, no extra infra.

## Why Airtable

- Free tier handles thousands of rows — way more content than you'll write
- The UI is good for human content planning (you'll edit Notes, schedule dates, set pillars from your phone)
- Has a real REST API with filters, sort, pagination
- Has a stable PAT auth model (no OAuth dance)
- Works with markdown in fields

For a content queue feeding a single agent, this beats Notion and beats a custom DB by a wide margin.

## Schema

One table, eight fields. That's it.

| Field | Type | Purpose |
|---|---|---|
| Name | single line | internal title for the row |
| Notes | multiline | the brief / draft / idea — agent rewrites this in voice |
| Status | select | Todo / Draft / In progress / Done |
| Scheduled Date | date | when to post |
| Pillar | select | RECEIPTS / ARCHITECTURE / HOT TAKE / BEHIND THE SCENES / PRODUCT |
| Type | select | Single tweet / Thread |
| Attachments | files | images, screenshots |
| Attachment Summary | aiText (Airtable AI) | auto-caption for the agent to read |

## The puller (~30 lines of shell)

```bash
#!/bin/bash
# pull_content.sh — fetches the next due content item.
set -euo pipefail

PAT=$(grep AIRTABLE_PAT ~/.agent-secrets/tokens.env | cut -d= -f2)
BASE="appXXXXXXXXXXXXXX"
TABLE="tblXXXXXXXXXXXXXX"

HORIZON=$(date -v+6H +%Y-%m-%d 2>/dev/null || date -d "+6 hours" +%Y-%m-%d)
FORMULA="AND(OR({Status}='Todo',{Status}='Draft'),OR({Scheduled Date}='',IS_BEFORE({Scheduled Date},'${HORIZON}')))"

curl -sG "https://api.airtable.com/v0/${BASE}/${TABLE}" \
    -H "Authorization: Bearer ${PAT}" \
    --data-urlencode "filterByFormula=${FORMULA}" \
    --data-urlencode "maxRecords=1" \
    --data-urlencode "sort[0][field]=Scheduled Date" \
    --data-urlencode "sort[0][direction]=asc" \
    | python3 -c "
import json, sys
d = json.load(sys.stdin)
records = d.get('records', [])
if not records: print('{}'); sys.exit(0)
r = records[0]
f = r.get('fields', {})
print(json.dumps({
    'record_id': r['id'],
    'name': f.get('Name', ''),
    'notes': f.get('Notes', ''),
    'pillar': f.get('Pillar', ''),
    'type': f.get('Type', ''),
    'scheduled_date': f.get('Scheduled Date', ''),
}, indent=2))
"
```

## Wake loop integration

```bash
# wake.sh fires every 2h. Step 1 is deterministic content check.
CONTENT=$("$VAULT/scripts/pull_content.sh")
if [ "$CONTENT" = "{}" ]; then
    log "no due content"; exit 0
fi
echo "$CONTENT" > "$VAULT/.wake-payload.json"
# Then ONE bounded claude -p call — see Recipe 01
```

## Where the LLM enters

Only after the shell confirms there's work. The LLM:
1. Reads the payload (the row)
2. Rewrites `Notes` in the agent's voice, matched to `Pillar` tone
3. Saves to `drafts/pending/`
4. Pushes to operator (see Recipe 02)

The LLM never queries Airtable directly. Shell is faster, cheaper, and doesn't hallucinate.

## Status writeback (when you're ready)

After successful post, PATCH the row:

```bash
curl -s -X PATCH "https://api.airtable.com/v0/${BASE}/${TABLE}" \
  -H "Authorization: Bearer $PAT" -H "Content-Type: application/json" \
  -d "{\"records\":[{\"id\":\"${RECORD_ID}\",\"fields\":{\"Status\":\"Done\"}}]}"
```

## Why this beats the alternatives

- **vs Notion DB:** API auth via OAuth is fiddly and Notion's API is rate-limited per integration. Airtable PAT is one string, no flow.
- **vs Postgres / Turso:** you'd need migrations, a UI, hosting. None of that exists in Airtable.
- **vs a Google Sheet:** Sheets API auth is fragile, schema changes break things, and the Sheets data model is too loose for select fields.
- **vs custom CMS:** you're 2-4 days from broken; Airtable is 30 min to working.

## Common mistakes

- **Don't have the LLM query Airtable.** Shell first. LLMs hallucinate filter formulas.
- **Don't store secrets in the row.** Notes is content, not config.
- **Don't skip the date filter.** Without it, your agent will pull the same row forever.
- **Use `typecast: true` on writes** so single-select fields accept string values without an exact match.

## Learn more

- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — full content pipeline including pillar-aware voice rewrites and post-success Airtable writeback
- [Recipe 01 — Bounded Wake Loop](../01-bounded-wake-loop/) — where the puller fits
- [Recipe 02 — Draft Approval Flow](../02-draft-approval-flow/) — what happens to the rewritten draft
