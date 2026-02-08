---
name: claude-cleanup
description: Fix flaky MCP connections, port conflicts, and Chrome disconnects. Run when MCPs stop working, Chrome says "not connected", or Google Workspace fails with port 8000 errors.
user_invocable: true
---

# Claude Cleanup

## Overview

Claude Desktop (Cowork) and Claude Code spawn MCP server processes that accumulate over time and never get cleaned up. This causes:
- **Port 8000 conflicts** blocking Google Workspace MCP OAuth
- **Zombie chrome-native-host** causing intermittent Chrome disconnects
- **Duplicate MCP servers** eating resources and causing flakiness

### The Cowork Multi-Chat Problem

Every Cowork chat spawns its own `workspace-mcp` process, but they all fight over port 8000 (needed for Google OAuth callbacks). Only one can win. Old chats hold the port hostage, so new chats can't authenticate.

**Permanent fix:** A wrapper script (`~/.local/bin/workspace-mcp-wrapper`) is installed that makes the newest chat always win by killing stale instances before starting. This runs automatically on every new session.

**Manual fix:** Run `claude-cleanup --google` when Google stops working mid-session.

## When to Use

- Google Workspace MCP fails / auth loops / "localhost refused to connect"
- MCP tools suddenly stop working mid-conversation
- Chrome extension shows "not connected" in Cowork
- Things feel generally flaky after running Claude for a while
- Proactively after long sessions or machine wake from sleep

## What to Do

Run the `claude-cleanup` script. Choose the right mode based on symptoms:

### Google auth broken (most common)
```bash
claude-cleanup --google
```
Use when: Google Docs/Drive/Sheets tools fail, auth link gives "localhost refused", port 8000 errors. Kills all workspace-mcp instances and frees port 8000. Start a new chat after.

### Standard cleanup (duplicate MCPs + port conflicts)
```bash
claude-cleanup
```
Use when: General MCP flakiness, tools timing out, multiple sessions running.

### Chrome fix (standard + restart Chrome)
```bash
claude-cleanup --chrome
```
Use when: Chrome extension disconnects, "Chrome isn't connected" errors, zombie native host.

### Nuclear option (kill all MCPs)
```bash
claude-cleanup --nuke
```
Use when: Nothing else works. Kills every MCP process. They respawn automatically on next use.

## Execution Steps

1. Ask the user what symptom they're experiencing (or infer from context)
2. Recommend the appropriate mode
3. Run the command via Bash
4. Report the results
5. **For --google:** Tell the user to start a NEW Cowork chat or Claude Code session. The wrapper will grab port 8000 and auth will work.
6. If port 8000 was freed, tell the user to retry their Google Workspace MCP tool
7. If Chrome was restarted, tell the user to reconnect the Chrome extension in Cowork

## Architecture

### Wrapper (`~/.local/bin/workspace-mcp-wrapper`)
- Configured as the MCP command for `google-workspace` (instead of calling `uvx workspace-mcp` directly)
- On startup: kills all existing workspace-mcp processes, frees port 8000, then starts fresh
- Ensures newest session always wins the port
- No user action needed — runs automatically

### Cleanup script (`~/.local/bin/claude-cleanup`)
- Manual override when things go wrong mid-session
- `--google` mode is the targeted fix for the most common problem
- Phases: duplicate MCPs -> port 8000 -> Chrome health -> targeted fixes -> nuclear

## Important Notes

- The wrapper script is at `~/.local/bin/workspace-mcp-wrapper`
- The cleanup script is at `~/.local/bin/claude-cleanup` (both on PATH)
- Port 8000 is specifically used by workspace-mcp for Google OAuth callbacks
- A healthy chrome-native-host has RSS > 1000KB; under 500KB = zombie
- After `--google` or `--nuke`, you MUST start a new chat/session for MCPs to respawn
