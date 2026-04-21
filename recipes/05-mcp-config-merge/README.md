# Recipe 05 — MCP Config Merge

**Problem:** You use Gmail, Calendar, GitHub, Supabase, Notion MCPs in your own Claude Code chat. You spin up an agent subprocess via `claude -p`. You ask it to read your email. It says "I don't have Gmail available."

You check. Your setup is fine. The agent just reads a different config.

## Why it happens

Claude has three MCP config layers, and they don't share:

| Layer | Path | Who reads it |
|---|---|---|
| Claude Desktop app | Internal app state (OAuth) | Your own chat window |
| User CLI scope | `~/.claude.json` | Every `claude -p` subprocess |
| Project scope | `<project>/.mcp.json` | Only that project |

Your agent subprocess reads the **user CLI scope**. Most MCPs you use in Claude Desktop never make it there.

There's often also a *bank file* at `~/.claude/mcp-configs/mcp-servers.json` containing 20+ MCPs that are configured but not wired into user scope. They sit unused.

## The fix

Merge the bank file into user scope, then add any Desktop-only MCPs explicitly.

```bash
python3 <<'PY'
import json
from pathlib import Path

user_cfg = Path.home() / ".claude.json"
bank = Path.home() / ".claude/mcp-configs/mcp-servers.json"

if bank.exists():
    Path(str(user_cfg) + ".bak").write_text(user_cfg.read_text())
    u = json.loads(user_cfg.read_text())
    b = json.loads(bank.read_text())
    existing = u.setdefault("mcpServers", {})
    added = []
    for name, cfg in b.get("mcpServers", {}).items():
        if name not in existing:
            existing[name] = cfg
            added.append(name)
    user_cfg.write_text(json.dumps(u, indent=2))
    print(f"added {len(added)} MCPs: {added}")
else:
    print("no bank file found — skipping merge step")
PY
```

Verify:
```bash
claude mcp list
```

Look for `✓ Connected` on the MCPs you expect. `✗ Failed to connect` often means placeholder values (like `YOUR_PROJECT_REF`) — edit `~/.claude.json` to replace with real IDs.

## Adding Desktop-only MCPs (Gmail, Calendar, etc.)

The Gmail / Calendar MCPs in Claude Desktop use app-level OAuth that a subprocess can't inherit. Install CLI-compatible equivalents:

```bash
claude mcp add --scope user gmail -- npx -y @gongrzhe/server-gmail-autoauth-mcp
claude mcp add --scope user google-calendar -- npx -y @gongrzhe/google-calendar-mcp
claude mcp add --scope user notion -- npx -y @notionhq/notion-mcp-server
claude mcp add --scope user gdrive -- npx -y @modelcontextprotocol/server-gdrive
```

Each requires OAuth on first use. Run:
```bash
claude mcp auth <name>
```

## After adding MCPs — always clear cached sessions

Your agent subprocess won't see new MCPs until a fresh session starts. See [Recipe 04 — Session Cache Reset](../04-session-cache-reset/).

## Diagnostic — prove the MCP actually reached the agent

Once the agent is restarted with fresh sessions, ask it in a message:

> *"Run `claude mcp list` via Bash and paste the output. What MCPs are connected?"*

If it hallucinates a list instead of running the command, you have a ground-truth problem on top of the config problem. See [Recipe 03](../03-ground-truth-rules/).

## Learn more

- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — config merge + session management playbook with the full reload chain baked in.
