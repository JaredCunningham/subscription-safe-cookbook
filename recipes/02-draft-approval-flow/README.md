# Recipe 02 — Draft → Telegram Approval Flow

**Problem:** You want autonomy without surrendering taste. Your agent should draft, you should approve, and only then should anything post.

**Solution:** Three folders, one Telegram push, one magic word.

## The flow

```
1. Agent drafts a post → writes file to drafts/pending/
2. Agent pushes draft to your Telegram
3. You reply "ok" / "edit <notes>" / "skip"
4. Agent parses your reply and acts:
   - ok    → move file to drafts/approved/ → run poster script → move to posted/
   - edit  → update draft per notes, re-push
   - skip  → move to pending/skipped-YYYY-MM-DD/ and log
```

## Folder structure

```
persona/
├── drafts/
│   ├── pending/      # awaiting your approval
│   ├── approved/     # greenlit, queued to post
│   └── skipped-YYYY-MM-DD/  # you said no
└── posted/           # actually live
```

## The Telegram push

```python
# notify.py — shell it out from your agent
import os, sys, requests

BOT_TOKEN = os.environ["TELEGRAM_BOT_TOKEN"]
CHAT_ID = int(os.environ["TELEGRAM_CHAT_ID"])

def push_draft(draft_path):
    body = open(draft_path).read()
    text = f"Draft: {draft_path}\n\n{body}\n\nReply: ok / edit / skip"
    r = requests.post(
        f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage",
        json={"chat_id": CHAT_ID, "text": text[:4000]},
    )
    r.raise_for_status()

if __name__ == "__main__":
    push_draft(sys.argv[1])
```

## Teaching the agent to handle replies

Add this block to your gateway's system prompt:

```markdown
## Approval Flow

When the operator replies to a draft ping with `ok` (case-insensitive, possibly "ok post it" or "ok looks good"):

1. Identify the draft. Usually it's the most recent draft you pushed. If ambiguous, ask.
2. Move the draft file from drafts/pending/ to drafts/approved/
3. Run your poster script on the approved file
4. Report back: the post URL and that you logged metrics. Only claim "posted" if the script returned ok:true and the file moved to posted/. Ground Truth Rule applies.

When operator replies `edit <notes>`:
- DO NOT post. Update the draft per notes, re-push via notify.py.

When operator replies `skip`:
- Move the draft to drafts/pending/skipped-YYYY-MM-DD/ and log the skip.

When operator replies `all ok` or `post them all`:
- Walk every draft in pending/ in filename order, run the full approval+post flow for each. Pause 30s between posts.
```

## Why this beats a web dashboard

- **Zero hosting** — Telegram IS the UI.
- **Mobile-first** — you approve from your phone during a commute, not a desk session.
- **Audit trail** — Telegram chat history IS the approval log.
- **Zero auth work** — your phone is already authenticated.

## Rules to keep this safe

1. **Agent never posts without file in approved/.** The mv is the approval marker.
2. **Agent never writes to posted/ itself.** Only the poster script does, and only on verified success.
3. **Telegram chat ID is hardcoded to you.** Gateway filters by chat ID, not by intent.
4. **`ok` without a recent draft does nothing.** If no draft is pending, the agent says "nothing to approve."

## What this prevents

Without this flow: autonomous agent that sometimes posts things you'd regret.
With this flow: agent drafts at 3am, you approve at 9am, the best version of you is always the one who ships.

## Learn more

- [Recipe 03 — Ground Truth Rules](../03-ground-truth-rules/) — so the agent never claims "posted" when the file didn't move.
- [Recipe 07 — X posting + metrics polling](../07-x-post-and-metrics/) — the actual poster script.
- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — full templates + working scripts.
