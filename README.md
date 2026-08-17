# Evidenso agent skills

Connect [Evidenso](https://evidenso.com) to your AI coding agent, and teach the
agent when to use it.

Evidenso runs product research against digital twin societies: simulated
audiences that answer interviews, surveys, preference tests and journey
questions. The tools reach your agent over MCP. The skill in this repo is the
routing layer on top: it tells the agent that "survey wealth managers about X"
means calling the survey tool, instead of answering from memory or searching
the web.

## Setup

Two steps. Install the skill, then connect the server. Do both in each client
you use. Installing needs Node and git, which you already have if you are
running any of these agents.

### 1. Install the skill

Run the line for the client you use. Each one puts the skill where that client
reads it, for every project on the machine.

Claude Code:

```bash
npx skills add Evidenso/agent-skills -a claude-code -g -y
```

Codex:

```bash
npx skills add Evidenso/agent-skills -a codex -g -y
```

Drop the `-g` to install into the current folder only, and drop the `-y` if
you would rather confirm each step.

Cursor reads its own rules format, so copy the rules file instead:

```bash
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/Evidenso/agent-skills/main/cursor/evidenso-research.mdc \
  -o .cursor/rules/evidenso-research.mdc
```

Use `~/.cursor/rules/` instead of `.cursor/rules/` to get it in every project.

Lovable can import the focused Design Feedback workflow directly. Open
**Settings → Skills → Add → Import from GitHub**, then paste:

```text
https://github.com/Evidenso/agent-skills/tree/main/lovable-design-feedback
```

Invoke it in a project with `/lovable-design-feedback` when you want Evidenso
to test the published app, propose evidence-backed changes, and wait for your
approval before editing.

### 2. Connect the server

Claude Code:

```bash
claude mcp add --transport http evidenso https://api.evidenso.com/mcp/
```

Codex:

```bash
codex mcp add evidenso --url https://api.evidenso.com/mcp/
```

Cursor, in `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "evidenso": {
      "url": "https://api.evidenso.com/mcp/"
    }
  }
}
```

Cursor asks you to approve a new MCP server before it will use it. Approve
Evidenso in the MCP settings, or run `cursor-agent mcp enable evidenso`.

Lovable: open **Connectors**, choose the custom **MCP** card labelled
**Connect your own MCP**, enter `https://api.evidenso.com/mcp/`, and use OAuth.
Do not use the MCP registry form.

### Sign in

Open your client and ask it something like "what persona groups do we have".
It opens a browser once so you can sign in to Evidenso. There are no API keys
to copy and nothing to paste into a config file.

## Check it worked

Ask your agent a normal research question, without naming any tool:

> Run a quick survey with wealth managers about automated meeting preparation.

It should call the Evidenso survey tool and come back with results from the
panel. If it answers from its own knowledge instead, the skill is not loaded.
Run the install command again and restart the client.

## Why the skill matters

Agents differ a lot in whether they reach for MCP tools on their own. Measured
across six days on identical prompts, with the tools connected and visible:

| Client | Picked the right Evidenso tool |
|---|---|
| Cursor | 93% |
| Claude Code | 66% |
| Codex | 6% |

With the skill installed, on the same prompts on the same day, the three
clients went from 52% to 86% overall, and Codex went from 1 out of 14 to 13
out of 14.

## What is in this repo

- `evidenso-research/SKILL.md`, the skill, in the [Agent Skills](https://agentskills.io) format
- `cursor/evidenso-research.mdc`, the same routing rules in Cursor's format
- `lovable-design-feedback/SKILL.md`, the approval-gated Lovable workflow for
  testing a published product and proposing changes

No code runs. There are no scripts, no install hooks and no network calls in
these files. Your agent reads the text and decides which tool to call. Every
call goes through your own Evidenso connection, with your own login.

## Keeping it current

The tool names in the routing table match the tools your Evidenso server
exposes. When a tool is renamed or added, this repo is updated. Run the install
command again to pick up the change.

## License

MIT
