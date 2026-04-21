# Recipe 01 — Bounded Wake Loop

**Problem:** You want your agent to wake up every N hours, check for work, and act. Naive approach = scheduled `claude -p` that runs an open-ended loop. That's a heartbeat. Heartbeats burn money.

**Solution:** Shell-deterministic wrapper + exactly one LLM call per wake. Cost per wake is fixed and small.

## The bad version

```bash
# DO NOT DO THIS
*/30 * * * * claude -p "Wake up. Check everything. Decide what to do. Act."
```

Why it's bad: the agent will happily churn through tokens for 10+ minutes deciding there's nothing to do. 48 wakes/day × 10 min × a long prompt = $200 API bill at the end of the week.

## The good version

```bash
#!/bin/bash
# wake.sh — runs via launchd every 2h
set -uo pipefail

VAULT="/Users/you/agent-vault"
LOG="$VAULT/logs/wake.log"

log() { echo "[$(date '+%Y-%m-%d %H:%M')] $*" >> "$LOG"; }
log "wake start"

# Kill switch (put a file at VAULT/STOP to disable)
[ -f "$VAULT/STOP" ] && { log "STOP present"; exit 0; }

# Business-hours gate — nothing fires outside 8am-10pm CT
HOUR=$(TZ=America/Chicago date +%H)
if [ "$HOUR" -lt 8 ] || [ "$HOUR" -ge 22 ]; then
    log "outside business hours"; exit 0
fi

# Deterministic check for work (no LLM yet)
CONTENT=$("$VAULT/scripts/pull_next_task.sh")
if [ "$CONTENT" = "{}" ] || [ -z "$CONTENT" ]; then
    log "no work queued"; exit 0
fi

# Stash the payload for the LLM to read
echo "$CONTENT" > "$VAULT/.wake-payload.json"

# ONE bounded claude call. No open loop. Explicit exit instruction.
PROMPT=$(cat <<'EOF'
You are executing one wake step. Stay focused.

1. Read VAULT/.wake-payload.json
2. Do the single task described there.
3. Log outcome to VAULT/actions.jsonl (one line)
4. Delete the payload file.
5. STOP. Do not start another task. Exit.
EOF
)

claude -p "$PROMPT" --model sonnet >> "$LOG" 2>&1
log "wake done (exit=$?)"
rm -f "$VAULT/.wake-payload.json"
```

## The launchd plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key><string>com.myagent.wake</string>
    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>/Users/you/agent-vault/scripts/wake.sh</string>
    </array>
    <key>StartInterval</key><integer>7200</integer>
    <key>RunAtLoad</key><false/>
    <key>StandardOutPath</key><string>/Users/you/agent-vault/logs/wake.out.log</string>
    <key>StandardErrorPath</key><string>/Users/you/agent-vault/logs/wake.err.log</string>
</dict>
</plist>
```

Load it:
```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.myagent.wake.plist
```

## Cost model

- **Shell wrapper cost:** $0. Always.
- **LLM call cost (on wakes with real work):** ~$0.01–0.05 per wake, bounded.
- **Heartbeat version cost:** $100–300/month, unbounded.

## Rules to keep this bounded

1. **The LLM prompt must say "STOP. Do not start another task. Exit."** Agents do what they're told to do, not what you hope they'll do.
2. **One `claude -p` call per wake.** No recursion. No "now go check Reddit."
3. **Deterministic gate before the LLM.** If there's no work, don't spend tokens.
4. **Business-hours gate.** Nothing at 3am.
5. **Kill switch file.** `touch VAULT/STOP` always works.

## Learn more

- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — the full wake-loop template with Airtable integration, Telegram drafts, and metrics polling.
