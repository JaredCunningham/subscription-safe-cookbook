# Recipe 07 — X Posting + Metrics Polling

**Problem:** Your agent drafts well. You approved a post. Now you need to actually post to X and measure what happens. Most "AI Twitter bot" tutorials skip the boring parts: idempotent posting, frontmatter stripping, UTM tagging, and metrics that loop back into learning.

**Solution:** A poster script that's strict about success vs failure, and a polling job that loops engagement back into your data files.

## Architecture

```
draft (markdown + frontmatter)
  ↓
post_x.py (parse → tag UTMs → post → write posted.jsonl + metrics seed)
  ↓
metrics_poll.py (hourly cron, polls X API for posts <7d old)
  ↓
weekly_eval.py (reads metrics + sales → writes patterns.md)
```

Three scripts, each does one thing. Idempotent, debuggable.

## post_x.py — the rules

1. **Refuse to post if file isn't in `drafts/approved/`.** Path check is the approval marker.
2. **Strip frontmatter** before posting. The body is the tweet, the YAML is metadata.
3. **Tag your own links with UTMs** so attribution works (see Gumroad webhook recipe).
4. **Enforce 280-char per chunk.** Threads split on `---` separator lines.
5. **Only write to `posted/` after the API returns 200 with a tweet ID.** Otherwise the agent will lie about what shipped (see Recipe 03).
6. **Append a metrics seed row immediately** so the polling job picks it up next cycle.

## Skeleton

```python
#!/usr/bin/env python3
import json, re, shutil, sys
from datetime import datetime, timezone
from pathlib import Path
from requests_oauthlib import OAuth1Session

X_API = "https://api.x.com/2/tweets"

def parse_draft(path: Path) -> tuple[dict, str]:
    text = path.read_text()
    m = re.match(r"^---\n(.*?)\n---\n(.*)$", text, re.DOTALL)
    if not m: return {}, text.strip()
    fm = dict(line.split(":", 1) for line in m.group(1).splitlines() if ":" in line)
    return {k.strip(): v.strip() for k,v in fm.items()}, m.group(2).strip()

def tag_links(text: str, campaign: str) -> str:
    """Append UTMs to your own domains so attribution works."""
    def _replace(m):
        url = m.group(0)
        if "utm_source" in url: return url
        sep = "&" if "?" in url else "?"
        return f"{url}{sep}utm_source=jared-x&utm_campaign={campaign}"
    return re.sub(
        r"https?://(?:\w+\.)?(yourdomain\.com|gumroad\.com)[^\s)>\]]*",
        _replace, text,
    )

def post(draft_path: Path):
    if "approved" not in draft_path.parts:
        sys.exit("refuse: must be in drafts/approved/")
    fm, body = parse_draft(draft_path)
    now = datetime.now(timezone.utc)
    campaign = f"agent-x-{now.strftime('%Y%m%d-%H%M')}"
    body = tag_links(body, campaign)

    chunks = re.split(r"\n\s*---\s*\n", body) if fm.get("action") == "thread" else [body]
    for c in chunks:
        if len(c) > 280: sys.exit(f"chunk over 280 chars")

    session = OAuth1Session(KEY, SECRET, ACCESS_TOKEN, ACCESS_SECRET)
    posted_ids, reply_to = [], None
    for chunk in chunks:
        payload = {"text": chunk}
        if reply_to: payload["reply"] = {"in_reply_to_tweet_id": reply_to}
        r = session.post(X_API, json=payload, timeout=30)
        r.raise_for_status()
        tid = r.json()["data"]["id"]
        posted_ids.append(tid)
        reply_to = tid

    head = posted_ids[0]
    # Write posted.jsonl row + seed metrics row + log action
    # Move file to posted/ ONLY now
    dest = LEARNING / "posted" / f"{now.strftime('%Y-%m-%d-%H%M')}-x-{head}.md"
    shutil.move(str(draft_path), str(dest))
    print(f"posted: https://x.com/yourhandle/status/{head}")
```

## metrics_poll.py — the rules

1. **Read posted.jsonl.** Filter to posts <7 days old.
2. **Batch-fetch up to 100 IDs at once** via `GET /2/tweets?ids=...`
3. **Request `public_metrics` AND `non_public_metrics`** — impressions live in non-public for OAuth-1.0a authenticated users.
4. **Append, never overwrite.** Each poll creates new rows in metrics.jsonl with `checked_at` and `hours_since_post`.
5. **Stop polling after 7 days.** Engagement plateaus, polling becomes noise.

## Skeleton

```python
def fetch_metrics(session, ids):
    out = {}
    for i in range(0, len(ids), 100):
        batch = ids[i:i+100]
        r = session.get("https://api.x.com/2/tweets",
            params={"ids": ",".join(batch),
                    "tweet.fields": "public_metrics,non_public_metrics"},
            timeout=30)
        for t in r.json().get("data", []):
            out[t["id"]] = {**t.get("public_metrics", {}), **t.get("non_public_metrics", {})}
    return out

# Run via launchd every hour:
# /usr/bin/python3 /path/to/metrics_poll.py
# StartInterval 3600
```

## What you measure (per post, per hour)

```json
{
  "post_id": "x_1234567890",
  "checked_at": "2026-04-21T05:00:00Z",
  "hours_since_post": 1,
  "impressions": 0,
  "likes": 0, "replies": 0, "reposts": 0, "bookmarks": 0,
  "link_clicks": 0,
  "engagement_rate": 0.0
}
```

After 7 days you'll have ~168 rows per post — enough to chart engagement decay, time-to-peak, and platform algorithm behavior.

## OAuth notes (the boring trap)

X has TWO OAuth flows. For *posting* you need OAuth 1.0a (consumer key/secret + access token/secret). OAuth 2.0 is for read-only operations on the v2 API. Most tutorials confuse these.

For non-public metrics (real impressions), you need OAuth 1.0a auth.

## Common mistakes

- **Writing to `posted/` before the API succeeds.** Your agent will then claim it shipped. See Recipe 03.
- **Forgetting the campaign tag in `posted.jsonl`** — without it, sales attribution can't connect a buy to a post.
- **Polling forever.** After 7 days, engagement is statistically frozen.
- **Not chunking thread posts at the right boundary.** Splitting mid-sentence kills the read.

## Learn more

- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — full poster + metrics scripts including thread support, retry logic, and weekly self-eval that reads from these files
- [Recipe 03 — Ground Truth Rules](../03-ground-truth-rules/) — why path-based approval matters
