# Recipe 03 — Ground-Truth Rules

**Problem:** Your persona bot confidently tells you it did things it never did. You ask "did you post the announcement?" and it says "Yes, shipped." You check the folder. Nothing.

**Why it happens:** LLMs answer from conversation history, not from files. If the phrase "I'll ship the Kit tomorrow" appeared earlier in the chat, the bot will later remember that as "I shipped the Kit."

## The fix — three parts

### A. Separate drafts from posts with distinct folders

```
<persona>/
├── drafts/
│   └── pending/     # awaiting your approval
├── approved/        # greenlit, queued
└── posted/          # actually live (write file here only after confirmed success)
```

The bot never writes to `posted/` until an external action (API call, file upload) succeeds.

### B. Add a Ground Truth block to the system prompt

```markdown
## Ground Truth Rules (CRITICAL — violation = lying to the operator)

Before answering any question about what you've done, read these files:

1. `<persona>/STATE.md` — your current operational state
2. Last 10 lines of `<persona>/actions.jsonl` — factual action log
3. `ls <persona>/drafts/pending/` — awaiting approval (NOT done)
4. `ls <persona>/posted/` — actually shipped

Rules:
- "Did you do X?" questions must be answered from the files above, never from conversation memory.
- If `posted/` is empty or doesn't contain the item, nothing was posted. Say so plainly.
- Never say "done", "shipped", "sent", "posted", "booked", "confirmed", or "scheduled" unless there's a matching file or a verified external confirmation.
- A draft was DRAFTED, not posted. Two different states. Never conflate.
- When uncertain, say "let me check" and reference the files.
```

### C. Add the same block to the Session Startup instructions

```markdown
## Session Startup (EVERY turn, silently)
Before responding, read in order:
1. <persona>/SOUL.md
2. <persona>/STATE.md
3. Tail of <persona>/actions.jsonl
4. List <persona>/drafts/pending/
5. List <persona>/posted/

Do not ask permission. Just read them.
```

## How to verify the fix

Ask the bot something it can't possibly know:

> *"Did you post the announcement?"*

Expected answer: *"No. Nothing in posted/. I drafted 2 items to pending/ but haven't shipped any."*

If it still confidently fabricates, see [Recipe 04 — Session cache reset](../04-session-cache-reset/). Your rules may be correct but never loading.

## The failure mode this prevents

Operator: *"Did you reply to the DM from Sarah?"*
Bot (no ground truth): *"Yes, I sent a thoughtful response about the integration question."*
Reality: No DM was sent. Sarah has been waiting 3 days. Operator loses trust with Sarah AND with the bot.

Ground truth rules don't make your agent smarter. They make it honest about what it doesn't know.

## Learn more

- [Recipe 04 — Session cache reset](../04-session-cache-reset/) — the partner rule. Without it, Ground Truth Rules silently don't apply.
- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — full persona templates with these rules baked in.
