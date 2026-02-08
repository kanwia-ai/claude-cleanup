# Claude Cleanup

Fix flaky MCP connections, port conflicts, and Chrome disconnects in Claude Desktop (Cowork) and Claude Code.

## The Problem

Every Cowork chat spawns its own `workspace-mcp` process, but they all fight over **port 8000** (needed for Google OAuth callbacks). Only one can win. Old chats hold the port hostage, so new chats can't authenticate. This is why Google Workspace auth fails repeatedly with "localhost refused to connect."

## The Solution

Two-layer defense:

1. **`workspace-mcp-wrapper`** — Runs automatically on every new session. Kills stale workspace-mcp instances before starting, so the newest chat always gets port 8000.
2. **`claude-cleanup`** — Manual override script with targeted modes for different symptoms.

## Install

```bash
# 1. Copy scripts to PATH
cp scripts/claude-cleanup ~/.local/bin/claude-cleanup
cp scripts/workspace-mcp-wrapper ~/.local/bin/workspace-mcp-wrapper
chmod +x ~/.local/bin/claude-cleanup ~/.local/bin/workspace-mcp-wrapper

# 2. Copy skill definition (for Claude Code)
mkdir -p ~/.claude/skills/claude-cleanup
cp skill.md ~/.claude/skills/claude-cleanup/skill.md

# 3. Reconfigure workspace-mcp to use the wrapper
# (replace YOUR_CLIENT_ID and YOUR_CLIENT_SECRET with your Google OAuth creds)
claude mcp remove "google-workspace" -s user
claude mcp add "google-workspace" -s user \
  -e GOOGLE_OAUTH_CLIENT_ID=YOUR_CLIENT_ID \
  -e GOOGLE_OAUTH_CLIENT_SECRET=YOUR_CLIENT_SECRET \
  -- ~/.local/bin/workspace-mcp-wrapper
```

## Usage

```bash
# Google auth broken (most common)
claude-cleanup --google

# General MCP flakiness
claude-cleanup

# Chrome extension disconnects
claude-cleanup --chrome

# Nuclear — kill all MCPs (they respawn)
claude-cleanup --nuke
```

After `--google` or `--nuke`, start a **new** Cowork chat or Claude Code session. The wrapper grabs port 8000 and auth works first try.

## How It Works

### The wrapper (`workspace-mcp-wrapper`)

Configured as the MCP command for `google-workspace` instead of calling `uvx workspace-mcp` directly. On startup it kills all existing workspace-mcp processes, frees port 8000, then starts fresh. The newest session always wins — no user action needed.

### The cleanup script (`claude-cleanup`)

| Phase | What it does |
|-------|-------------|
| 1 | Kills duplicate MCP server processes (keeps 2 newest per type) |
| 2 | Detects and fixes port 8000 conflicts, checks wrapper is installed |
| 3 | Chrome native host health check (zombie detection) |
| 4 | Chrome restart (`--chrome`) |
| 5 | Targeted Google fix (`--google`) — kills all workspace-mcp, frees port |
| 6 | Nuclear option (`--nuke`) — kills every MCP process |

## Why This Happens

Claude Desktop (Cowork) has no concept of "closing" a chat. Each chat spawns its own MCP server processes. Over time you accumulate dozens of `workspace-mcp`, `slack-mcp-server`, etc. processes. The `workspace-mcp` OAuth callback requires port 8000, and when multiple instances compete for it, auth breaks silently — Google redirects the OAuth callback to the wrong process, so your token never arrives.
