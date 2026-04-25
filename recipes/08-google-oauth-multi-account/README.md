# Recipe 08 — Multi-Account Google OAuth

**Problem:** Your operator has a personal Gmail. They have a business Gmail. Your agent has its own Gmail. You want one CLI that can read/send across all three without:

- Re-OAuthing every script run
- Storing creds in 12 places
- Mixing the operator's email with the agent's email at runtime

Most tutorials show one account. Multi-account introduces real bugs: state collisions, redirect URI conflicts, library libraries that assume single-tenant.

**Solution:** One OAuth helper script per account. One token file per account. One CLI that takes `--account` and loads the right token.

## Architecture

```
~/.agent-secrets/
├── google_oauth_simple.py    # one-time per-account auth
├── google_cli.py             # the CLI agents shell out to
├── google-token-jared.json
├── google-token-britney-personal.json
└── google-token-britney-business.json
```

Three accounts, three tokens, one CLI. Agents pick which one with `--account jared`.

## The OAuth helper (state-free, robust)

The `google-auth-oauthlib` library has a `state` parameter for CSRF protection. In a desktop loopback flow on your own machine, state mismatch errors block legitimate auth — browsers cache old tabs, autofill picks stale URLs. **Skip state** for local OAuth. CSRF protection is meaningful for cross-site flows, not for `localhost:8765` on your laptop.

```python
#!/usr/bin/env python3
"""
Minimal Google OAuth flow, no state check, port 8765.
Tolerates browser weirdness and old cached tabs.
"""
import http.server, json, socketserver, sys, threading, urllib.parse, urllib.request
from pathlib import Path

SCOPES = [
    "https://www.googleapis.com/auth/gmail.modify",
    "https://www.googleapis.com/auth/gmail.send",
    "https://www.googleapis.com/auth/calendar",
    "https://www.googleapis.com/auth/drive.readonly",
    "openid",
    "https://www.googleapis.com/auth/userinfo.email",
]
CLIENT_SECRETS = Path("/path/to/google-oauth-credentials.json")
SECRETS_DIR = Path("/Users/you/.agent-secrets")
PORT = 8765

def run(slug: str):
    creds = json.load(CLIENT_SECRETS.open())["installed"]
    redirect = f"http://localhost:{PORT}"
    auth_url = "https://accounts.google.com/o/oauth2/auth?" + urllib.parse.urlencode({
        "response_type": "code",
        "client_id": creds["client_id"],
        "redirect_uri": redirect,
        "scope": " ".join(SCOPES),
        "access_type": "offline",
        "prompt": "consent",
    })
    print(f"\nOpen this in your browser:\n\n{auth_url}\n")

    received = {}

    class Handler(http.server.BaseHTTPRequestHandler):
        def log_message(self, *a, **k): return
        def do_GET(self):
            qs = urllib.parse.parse_qs(urllib.parse.urlparse(self.path).query)
            received["code"] = qs.get("code", [None])[0]
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b"<h2>Authorized. Close this tab.</h2>")

    socketserver.TCPServer.allow_reuse_address = True  # critical for retries
    with socketserver.TCPServer(("localhost", PORT), Handler) as srv:
        threading.Thread(target=srv.serve_forever, daemon=True).start()
        import time
        deadline = time.time() + 600
        while time.time() < deadline and not received: time.sleep(1)
        srv.shutdown()

    if not received.get("code"):
        sys.exit("timeout waiting for code")

    # Exchange code for tokens
    body = urllib.parse.urlencode({
        "code": received["code"],
        "client_id": creds["client_id"],
        "client_secret": creds["client_secret"],
        "redirect_uri": redirect,
        "grant_type": "authorization_code",
    }).encode()
    tok = json.loads(urllib.request.urlopen(
        "https://oauth2.googleapis.com/token", data=body).read())

    out = {
        "token": tok["access_token"],
        "refresh_token": tok.get("refresh_token"),
        "token_uri": "https://oauth2.googleapis.com/token",
        "client_id": creds["client_id"],
        "client_secret": creds["client_secret"],
        "scopes": tok["scope"].split(),
    }
    p = SECRETS_DIR / f"google-token-{slug}.json"
    p.write_text(json.dumps(out, indent=2))
    p.chmod(0o600)
    print(f"saved {p}")

if __name__ == "__main__":
    run(sys.argv[1])
```

Run once per account:
```bash
python3 google_oauth_simple.py jared
python3 google_oauth_simple.py britney-personal
python3 google_oauth_simple.py britney-business
```

## The CLI agents call

```python
#!/usr/bin/env python3
"""
Google CLI for agents. One account at a time.
Usage:
    python3 google_cli.py --account jared gmail-search --query "interview" --limit 5
    python3 google_cli.py --account britney-personal calendar-today
"""
import argparse, json, sys
from pathlib import Path
from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build

ALLOWED = {"jared", "britney-personal", "britney-business"}
SECRETS = Path("/Users/you/.agent-secrets")

def load_creds(slug):
    if slug not in ALLOWED: sys.exit(f"unknown: {slug}")
    p = SECRETS / f"google-token-{slug}.json"
    d = json.loads(p.read_text())
    creds = Credentials(**{k: d[k] for k in ["token","refresh_token","token_uri","client_id","client_secret","scopes"]})
    if not creds.valid:
        creds.refresh(Request())
        d["token"] = creds.token
        p.write_text(json.dumps(d, indent=2))
        p.chmod(0o600)
    return creds

def gmail_search(creds, query, limit):
    svc = build("gmail", "v1", credentials=creds)
    res = svc.users().messages().list(userId="me", q=query, maxResults=limit).execute()
    out = []
    for m in res.get("messages", []):
        msg = svc.users().messages().get(userId="me", id=m["id"],
            format="metadata", metadataHeaders=["From","Subject","Date"]).execute()
        h = {x["name"]: x["value"] for x in msg["payload"]["headers"]}
        out.append({"id": m["id"], "from": h.get("From"), "subject": h.get("Subject"),
                    "date": h.get("Date"), "snippet": msg.get("snippet","")[:200]})
    print(json.dumps(out, indent=2))

# Add: gmail_read, gmail_send, calendar_today, calendar_range, whoami
# Each is ~5-10 lines using the same `creds` and the appropriate googleapiclient build.

def main():
    p = argparse.ArgumentParser()
    p.add_argument("--account", required=True, choices=sorted(ALLOWED))
    sub = p.add_subparsers(dest="cmd", required=True)
    s = sub.add_parser("gmail-search"); s.add_argument("--query"); s.add_argument("--limit", type=int, default=10)
    args = p.parse_args()
    creds = load_creds(args.account)
    if args.cmd == "gmail-search": gmail_search(creds, args.query, args.limit)

if __name__ == "__main__": main()
```

## Critical gotchas

1. **`socketserver.TCPServer.allow_reuse_address = True`** must be set BEFORE creating the server — `srv.allow_reuse_address = True` after `__init__` is too late. macOS holds the port in TIME_WAIT for ~60s; without this you'll hit "Address already in use" on retries.

2. **Each account needs to be added as a "Test User"** in the Google Cloud Console OAuth consent screen if your project is in "Testing" mode. Otherwise the user sees "Access blocked: app has not completed verification" and the flow dies.

3. **Don't share token files between agents.** Jared uses `google-token-jared.json` only. Raj uses the operator's tokens only. Enforce in the CLI's allowed-slugs list, not just trust.

4. **Refresh token rotation:** Google may issue a new refresh_token on each refresh. Persist whichever you got back.

5. **Scopes are cumulative on first auth, not retroactive.** If you OAuth with Calendar+Drive scopes, then later want Gmail, you must re-auth with the full superset. Plan scopes upfront.

## Per-agent access enforcement

Your prompt for each agent specifies which `--account` slugs are allowed:

```markdown
# In Jared's system prompt
You are only authorized to use --account jared. Britney's two accounts (britney-personal, britney-business) are Raj's domain, not yours.
```

```markdown
# In Raj's system prompt
You are NOT authorized to use --account jared. That's Jared's inbox.
```

Enforcement is in the CLI's whitelist + the prompt. Both layers matter.

## Common mistakes

- **One token file with multiple identities** — bugs forever. One file per account.
- **OAuth flow inside a long-running process** — port collisions, hung threads. Make OAuth a separate one-shot script.
- **Hardcoding the client_id/secret in the CLI** — keep them in the credentials JSON the helper reads, never in committed code.
- **Running with `prompt=consent` always** — fine for first auth, wasteful for refresh. Keep `prompt=consent` because you want a refresh_token guaranteed; remove if you want silent re-auth.

## Learn more

- [The Subscription-Safe AI Kit](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit) — full multi-account CLI with all subcommands, account-scoped enforcement, and refresh handling
- [Recipe 09 — Sealed-Agent Security Posture](../09-sealed-agent-security/) — why Jared can't access Britney's tokens
