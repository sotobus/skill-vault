---
name: remote-control
source_url: https://code.claude.com/docs/en/remote-control
source_type: manual
category: productivity
safety_rating: safe
date_added: 2026-05-26
version: built-in (requires Claude Code v2.1.51+)
tags: [remote, mobile, web, session, continuity, built-in]
---

# Remote Control

## Description

Built-in Claude Code feature that lets you continue a local Claude Code session from any other device — your phone, tablet, or any browser at claude.ai/code. When active, your local process registers with the Anthropic API and streams messages to/from connected devices over outbound HTTPS only. Your filesystem, MCP servers, and project config all stay local; the web/mobile interface is just a window into that running session. Invoke from an existing session with `/remote-control` (alias `/rc`), at startup with `claude --remote-control`, or as a persistent server with `claude remote-control`.

## Security Analysis

- **Rating**: safe
- **Allowed Tools**: N/A — built-in feature, uses Claude Code's existing permission system
- **Findings**:
  1. **Allowed-tools scope**: No extra tool grants required; inherits whatever the active session already has.
  2. **Destructive shell commands**: None.
  3. **Network calls**: Outbound HTTPS to Anthropic API (port 443) only. No inbound ports opened on the machine. Well-documented behavior, same transport as any Claude Code session.
  4. **File system writes**: None from the feature itself. Session state is managed in memory.
  5. **Environment variable access**: Uses Claude Code's existing OAuth session token. Does not read additional environment variables or credential files.
  6. **Obfuscation**: None. Feature is fully documented at code.claude.com.
  7. **Credential file access**: Relies on Claude Code's own managed OAuth credentials, not direct access to `~/.ssh`, `~/.aws`, or other credential files.
  8. **Dynamic execution**: None.
  9. **Network endpoints**: api.anthropic.com only — the same endpoint used by all Claude Code traffic.
  10. **Outbound data**: Conversation messages travel over TLS to the Anthropic API, identical to normal Claude Code usage. No additional data exfiltration.
  11. **Process spawning**: No background daemons. Server mode runs in the foreground; `--spawn=worktree` creates git worktrees within the repo.
  12. **Description accuracy**: Behavior matches documentation precisely. Official Anthropic feature.
  13. **Instruction injection**: None.

## Install Command

```bash
# Built-in — no installation required. Requires Claude Code v2.1.51+.

# From an existing session:
/remote-control
# or alias:
/rc

# Start a new interactive session with remote control enabled:
claude --remote-control "My Project"

# Start in server mode (accepts multiple remote connections):
claude remote-control --name "My Project"
```

## Original SKILL.md Content

<details>
<summary>Click to expand — official documentation excerpt</summary>

```
Source: https://code.claude.com/docs/en/remote-control

FEATURE: /remote-control (alias /rc)
REQUIRES: Claude Code v2.1.51+, claude.ai subscription (Pro/Max/Team/Enterprise)

INVOCATION MODES
----------------
1. From existing session:   /remote-control [name]
2. Interactive + remote:    claude --remote-control [name]
3. Server mode:             claude remote-control [flags]

SERVER MODE FLAGS
-----------------
--name "title"                   Custom session title shown at claude.ai/code
--spawn same-dir|worktree|session  How concurrent sessions share the working directory
--capacity N                     Max concurrent sessions (default 32)
--sandbox / --no-sandbox         Enable filesystem/network isolation
--verbose                        Show detailed connection logs

HOW IT WORKS
------------
- Local Claude Code process makes outbound HTTPS requests to Anthropic API only
- No inbound ports opened on your machine
- All traffic over TLS; short-lived credentials scoped to each session
- Web/mobile client is a window into your local session
- Filesystem, MCP servers, and project config remain fully local

CONNECT FROM ANOTHER DEVICE
----------------------------
- Open the session URL in any browser → claude.ai/code
- Scan the QR code (spacebar toggles QR in server mode)
- Find session by name in claude.ai/code session list or Claude mobile app

MOBILE PUSH NOTIFICATIONS
--------------------------
Requires Claude Code v2.1.110+. Enable via /config → "Push when Claude decides".
Claude sends a push when a long task finishes or it needs a decision.

LIMITATIONS
-----------
- One remote session per interactive process (use server mode for multiple)
- Local process must stay running; closing terminal ends the session
- Network outage > ~10 min causes timeout
- /ultraplan disconnects Remote Control (both use claude.ai/code interface)
- Some commands (e.g. /mcp, /resume) are local-terminal only
```

</details>

## Notes

- Requires a claude.ai subscription (Pro, Max, Team, or Enterprise). API keys are **not** supported.
- On Team and Enterprise plans, an admin must enable the Remote Control toggle at claude.ai/admin-settings/claude-code.
- To enable for every session automatically: run `/config` → set **Enable Remote Control for all sessions** to `true`.
- If `/remote-control` returns "Unknown skill", this is a known intermittent bug — check [issue #29265](https://github.com/anthropics/claude-code/issues/29265). Workaround: upgrade Claude Code (`npm i -g @anthropic-ai/claude-code`) or restart the session.
