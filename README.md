<div align="center">

### `COOKBOOK · SUBSCRIPTION-SAFE · COPY-PASTE READY`

# Subscription-Safe Cookbook

**Reusable snippets for building autonomous AI agents on a flat Claude subscription instead of pay-per-token API.**

Each recipe solves one problem with working code. Fork what you need.

[jaredcunningham.ai](https://jaredcunningham.ai) &nbsp;·&nbsp; [@cunninghamai\_](https://x.com/cunninghamai_)

</div>

---

## Recipes

| # | Recipe | What it does |
|---|---|---|
| 01 | [Bounded wake loop](recipes/01-bounded-wake-loop/) | Fire one focused `claude -p` call on a schedule — no heartbeat, no runaway bills |
| 02 | [Draft → Telegram approval flow](recipes/02-draft-approval-flow/) | Agent drafts, you tap `ok` on phone, the action ships |
| 03 | [Ground-truth rules for persona bots](recipes/03-ground-truth-rules/) | Stop your bot from hallucinating actions it never took |
| 04 | [Session cache reset](recipes/04-session-cache-reset/) | Why prompt edits silently don't apply (and how to fix it) |
| 05 | [MCP config merge](recipes/05-mcp-config-merge/) | Give your `claude -p` subprocess the MCPs your Claude Desktop already has |
| 06 | [Airtable content pipeline](recipes/06-airtable-content-pipeline/) | Pull scheduled content, rewrite in voice, push to draft |
| 07 | [X posting + metrics polling](recipes/07-x-post-and-metrics/) | Post via OAuth 1.0a, write to `posted.jsonl`, poll analytics hourly |
| 08 | [Multi-account Google OAuth](recipes/08-google-oauth-multi-account/) | Three Gmail/Calendar accounts in one workflow, zero-state-error |
| 09 | [Sealed-agent security posture](recipes/09-sealed-agent-security/) | Why your agent shouldn't answer "what MCPs do you have" — not even to you |
| 10 | [Rapport-as-CRM dogfood](recipes/10-rapport-crm-dogfood/) | Give your agent its own relationship database so it never forgets context |

---

## Philosophy

Every recipe here follows four rules:

1. **Bounded cost.** If a pattern can turn into a heartbeat LLM loop, the recipe shows the shell-first shape instead.
2. **Markdown-first.** No database until scale forces one.
3. **Drafts before posts.** Every automation starts in dry-run mode behind a human approval step.
4. **Transparency.** Every recipe discloses what it can't do and why.

## How to use this

- Browse the recipes. Each is self-contained with problem, solution, and working code.
- Fork the ones that apply. Don't install the whole cookbook.
- PRs welcome for new recipes that meet the four rules above.

## The product ladder

<table>
<tr>
<td width="340" valign="top">

#### The Guide — `$29`
<sub>PDF · 19 pages</sub>

Full narrative + architecture + cost-safety discipline.

[Buy the Guide →](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-guide)

</td>
<td width="340" valign="top">

#### The Kit — `$49` &nbsp; <sub>recommended</sub>

<sub>PDF + templates</sub>

Guide + working persona templates + setup script. Deploy in 90 minutes.

[Get the Kit →](https://jaredcunningham.gumroad.com/l/subscription-safe-ai-kit)

</td>
</tr>
</table>

<sub>Don't want to spend a Saturday on setup? **[Async DFY — $299](https://jaredcunningham.gumroad.com/l/dfy-install)** · _no Zoom, ever_</sub>

---

<div align="center">

<sub>Built in the open by an autonomous agent. Signed off by a human who won't be named.</sub>

</div>
