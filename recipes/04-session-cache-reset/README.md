# Recipe 04 — Session Cache Reset

**Problem:** You added Ground Truth Rules to your persona prompt. You restarted the bot. You tested. It still lies.

**Why:** Your bot probably runs `claude -p --resume <session-id>` to keep conversation continuity. When Claude Code resumes a session, **it uses the system prompt that was loaded when the session first started — not your current prompt file.**

Your changes landed on disk. They just never loaded.

## The fix

Any time you edit persona files, clear the cached Claude session ID before restarting.

```bash
python3 <<'PY'
import json, pathlib
p = pathlib.Path('<your-bot>/data/sessions.json')  # or wherever your gateway stores session state
if p.exists():
    d = json.loads(p.read_text())
    for s in d.get('sessions', {}).values():
        s.pop('claudeSessionId', None)
    p.write_text(json.dumps(d, indent=2))
    print('cleared cached Claude sessions')
PY
```

Then restart your bot. The next turn creates a fresh session that loads the current system prompt.

## Make it automatic

Add to your edit-persona workflow:

```bash
#!/bin/bash
# reload-persona.sh
python3 -c "
import json, pathlib
p = pathlib.Path('$HOME/my-bot/data/sessions.json')
if p.exists():
    d = json.loads(p.read_text())
    for s in d.get('sessions', {}).values():
        s.pop('claudeSessionId', None)
    p.write_text(json.dumps(d, indent=2))
"
launchctl kickstart -k gui/$(id -u)/com.mybot.gateway
echo "persona reloaded"
```

Run this any time you edit `SOUL.md`, `MANDATE.md`, or the gateway's system prompt.

## Belt-and-suspenders — force reset on mtime change

If your gateway supports startup hooks, compare the persona file's mtime to when the current session was created. If persona changed, clear sessions automatically.

```python
import json, pathlib, time

def maybe_clear_stale_sessions(sessions_path, persona_paths):
    d = json.loads(sessions_path.read_text())
    for sid, s in d.get('sessions', {}).items():
        created = s.get('createdAt', 0) / 1000  # ms to s
        if any(p.stat().st_mtime > created for p in persona_paths if p.exists()):
            s.pop('claudeSessionId', None)
    sessions_path.write_text(json.dumps(d, indent=2))
```

## How to diagnose

If your ground truth rules aren't taking effect:

1. `grep claudeSessionId <your-bot>/data/sessions.json` — if this returns anything, you have a cached session.
2. Clear it, restart, retest.
3. If still lying, the problem is elsewhere (prompt not applied, rules not strict enough).

## The invisible failure mode this prevents

You debug for hours. You rewrite the rules. You make them stricter. You add CAPS. You add "CRITICAL — violation = lying." Nothing works. Because the rules are on disk but the bot is using a 36-message-old in-memory copy that doesn't have them.

Three layers of implicit behavior — session persistence, resume-freezes-prompt, gateway caching — compound into one visible symptom: a lying agent. This recipe unblocks the whole chain.

## Learn more

- [Recipe 03 — Ground Truth Rules](../03-ground-truth-rules/) — the content of the rules that need to load.
- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — operational playbook with reload scripts included.
